# Kubernetes 모니터링/관측성 솔루션 비교·분석

> "클러스터(인프라)와 그 위에 배포된 애플리케이션"을 모니터링하는 관점에서, Prometheus·Grafana를 비롯해 주로 쓰이는 솔루션들을 **수집 → 저장 → 시각화/알림** 계층과 **관측성 3대 축(메트릭·로그·트레이스)** 으로 나누어 비교합니다.

---

## 1. 먼저 정리: 무엇을, 어떤 축으로 보나

### 1.1 모니터링 대상의 두 층위

| 대상                | 무엇을 보나                                                 | 대표 데이터 소스                                          |
| ------------------- | ----------------------------------------------------------- | --------------------------------------------------------- |
| **클러스터/인프라** | 노드 CPU·메모리·디스크, 파드 상태, 스케줄링, etcd, API 서버 | node-exporter, kube-state-metrics, cAdvisor(kubelet 내장) |
| **애플리케이션**    | 요청율·에러·지연(RED), 비즈니스 메트릭, 로그, 분산 트레이스 | 앱 계측(OTel SDK), `/metrics` 엔드포인트                  |

### 1.2 관측성의 축 (3 pillars + α)

| 축                     | 질문                       | 대표 솔루션                               |
| ---------------------- | -------------------------- | ----------------------------------------- |
| **Metrics(메트릭)**    | "얼마나? 추세는?"          | Prometheus, VictoriaMetrics, Mimir/Thanos |
| **Logs(로그)**         | "무슨 일이 있었나?"        | Loki, ELK/EFK(Elasticsearch·OpenSearch)   |
| **Traces(트레이스)**   | "요청이 어디서 느려졌나?"  | Tempo, Jaeger, Zipkin                     |
| **Profiles(프로파일)** | "코드 어디서 자원을 쓰나?" | Pyroscope                                 |

> 메트릭은 "이상 징후 탐지", 로그는 "원인 파악", 트레이스는 "분산 시스템에서 병목 위치 추적"에 강합니다. 셋을 **상관(correlate)** 시키는 것이 현대 관측성의 핵심입니다.

---

## 2. 전체 아키텍처 (데이터 흐름)

```mermaid
flowchart LR
  subgraph SRC["소스"]
    n["노드<br/>(node-exporter)"]
    k["K8s 상태<br/>(kube-state-metrics)"]
    c["컨테이너<br/>(cAdvisor)"]
    app["애플리케이션<br/>(OTel SDK / /metrics)"]
  end

  subgraph COL["수집 계층"]
    otel["OpenTelemetry Collector<br/>/ Grafana Alloy<br/>/ Fluent Bit"]
    prom["Prometheus<br/>(pull scrape)"]
  end

  subgraph STORE["저장 계층"]
    m["Metrics<br/>(Prometheus / VictoriaMetrics<br/>/ Mimir·Thanos)"]
    l["Logs<br/>(Loki / Elasticsearch)"]
    t["Traces<br/>(Tempo / Jaeger)"]
  end

  subgraph VIZ["시각화·알림"]
    g["Grafana"]
    a["Alertmanager"]
  end

  n --> prom
  k --> prom
  c --> prom
  app --> otel
  prom --> m
  otel --> m
  otel --> l
  otel --> t
  m --> g
  l --> g
  t --> g
  m --> a
```

텍스트 흐름:

```
[노드/파드/앱] → [수집: Prometheus scrape · OTel Collector/Alloy · Fluent Bit]
              → [저장: 메트릭 / 로그 / 트레이스 백엔드]
              → [Grafana(대시보드) + Alertmanager(알림)]
```

---

## 3. 수집(Collection) 계층

| 컴포넌트                    | 역할                                                                                                                                                                                                                                         |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **node-exporter**           | 노드 하드웨어/OS 메트릭 노출                                                                                                                                                                                                                 |
| **kube-state-metrics**      | K8s 오브젝트 상태(Deployment·Pod·Job 등)를 메트릭으로                                                                                                                                                                                        |
| **cAdvisor**                | 컨테이너 리소스 사용량(kubelet 내장)                                                                                                                                                                                                         |
| **Prometheus(scrape)**      | 위 `/metrics`를 **pull** 방식으로 수집                                                                                                                                                                                                       |
| **OpenTelemetry Collector** | 메트릭·로그·트레이스를 받아 가공·라우팅(벤더 중립)                                                                                                                                                                                           |
| **Grafana Alloy**           | <cite index="26-1">과거 Grafana Agent의 후신으로, DaemonSet으로 노드마다 동작하며 로그를 K8s 메타데이터로 보강해 Loki로 전송</cite>. <cite index="30-1">Prometheus·OpenTelemetry·Loki·Pyroscope를 지원하는 통합 텔레메트리 파이프라인</cite> |
| **Fluent Bit / Fluentd**    | 경량 로그 수집·전달                                                                                                                                                                                                                          |

### Push vs Pull

- **Prometheus = Pull**: Prometheus가 대상의 `/metrics`를 주기적으로 긁어옴. 서비스 디스커버리로 동적 타깃 관리, "스크랩 실패=대상 다운" 판단이 쉬움. <cite index="24-1">pull 모델로 타깃을 스크랩하며 PromQL로 강력한 쿼리를 지원, K8s 환경의 사실상 표준</cite>.
- **OTel/대부분의 APM = Push**: 에이전트가 백엔드로 밀어 넣음. 단기 잡(batch)·서버리스에 유리.

---

## 4. 축별 솔루션 분석

### 4.1 메트릭(Metrics)

| 솔루션                        | 특징                                                                           | 적합 상황                           |
| ----------------------------- | ------------------------------------------------------------------------------ | ----------------------------------- |
| **Prometheus**                | 사실상 표준, PromQL, pull, 로컬 TSDB. 최신 3.x는 네이티브 OTLP 수집 지원       | 거의 모든 K8s 클러스터의 기본       |
| **VictoriaMetrics**           | Prometheus 호환, 더 낮은 자원·높은 압축, 장기 저장에 강함                      | 고카디널리티·대규모·장기 보존       |
| **Thanos / Mimir(구 Cortex)** | Prometheus 앞단/뒤에 붙여 **장기 저장·글로벌 쿼리·HA** 제공(오브젝트 스토리지) | 멀티 클러스터·장기 보존이 필요할 때 |

> 단일 Prometheus는 로컬 디스크 보존이 짧고 단일 인스턴스 한계가 있어, **장기 보존·멀티클러스터**가 필요하면 Thanos/Mimir/VictoriaMetrics를 함께 씁니다.

### 4.2 로그(Logs) — Loki vs ELK/EFK

| 구분         | Loki                                                                           | ELK/EFK (Elasticsearch·OpenSearch)              |
| ------------ | ------------------------------------------------------------------------------ | ----------------------------------------------- |
| 인덱싱       | **라벨만 인덱싱**(본문 인덱싱 X) → 저비용                                      | 전문(full-text) 인덱싱 → 강력하지만 무겁고 비쌈 |
| 쿼리         | LogQL(PromQL 유사)                                                             | Lucene/KQL, 강력한 검색·분석                    |
| 비용/운영    | 가볍고 저렴, 오브젝트 스토리지 활용                                            | 자원 소모 크고 운영 복잡                        |
| Grafana 통합 | 네이티브, 메트릭과 자연스러운 상관                                             | Kibana 중심(별도 UI)                            |
| 사례         | <cite index="27-1">Loki가 Paytm Insider의 로깅·모니터링 비용을 75% 절감</cite> | 복잡한 로그 분석·검색이 핵심일 때               |

> **메트릭과 같은 라벨 체계로 상관**하고 싶고 비용을 아끼려면 Loki, **풍부한 전문 검색·로그 분석**이 핵심이면 ELK/EFK.

### 4.3 트레이스(Traces) — Tempo vs Jaeger vs Zipkin

| 솔루션     | 특징                                                                                                                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Tempo**  | <cite index="26-1">인덱싱 없이 trace ID로 빠르게 조회 → 대규모에서 Jaeger·Zipkin보다 저렴</cite>. <cite index="26-1">OTLP로 수집되어 백엔드 중립적이며, 트레이스에서 RED 메트릭과 서비스 그래프를 자동 생성</cite> |
| **Jaeger** | CNCF 졸업, 성숙. 자체 스토리지(ES/Cassandra) 필요, 인덱싱으로 검색 강함                                                                                                                                            |
| **Zipkin** | 오래된 경량 트레이싱, 단순                                                                                                                                                                                         |

> 트레이스는 이제 **OTLP(OpenTelemetry 표준)** 로 보내는 게 정석이라, 백엔드(Tempo/Jaeger)를 나중에 바꿔도 앱 계측은 그대로입니다.

### 4.4 시각화·알림

- **Grafana**: 메트릭·로그·트레이스·프로파일을 **하나의 대시보드에서 상관**. 사실상 표준 시각화 레이어.
- **Alertmanager**: Prometheus 알림 규칙을 받아 라우팅·중복제거·억제, Slack/PagerDuty/이메일 등으로 발송. (Grafana 자체 Alerting도 가능)

### 4.5 프로파일링(4번째 축)

- **Pyroscope**: 연속 프로파일링(CPU/메모리)으로 "코드 레벨에서 어디가 비싼가"를 봄. Grafana 스택에 통합.

---

## 5. 대표 스택 비교

| 스택                      | 구성                                                             | 강점                                                                                                      | 고려점                                                   |
| ------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **kube-prometheus-stack** | Prometheus Operator + Grafana + Alertmanager + exporters         | <cite index="29-1">Helm으로 손쉽게 설치되는 사실상 표준 메트릭 스택</cite>. K8s 인프라 모니터링 즉시 구성 | 로그/트레이스는 별도                                     |
| **Grafana LGTM**          | **L**oki + **G**rafana + **T**empo + **M**imir(+Alloy/Pyroscope) | 메트릭·로그·트레이스·프로파일 **한 벤더로 통합·상관**, 오브젝트 스토리지로 저비용                         | 컴포넌트가 많아 학습·운영 필요                           |
| **ELK/EFK**               | Elasticsearch/OpenSearch + Fluentd/Fluent Bit + Kibana           | 강력한 로그 검색·분석                                                                                     | 무겁고 비용·운영 부담 큼                                 |
| **VictoriaMetrics 스택**  | VictoriaMetrics(+Grafana)                                        | 고카디널리티·장기보존·저자원                                                                              | 생태계는 Prometheus가 더 큼                              |
| **상용 SaaS**             | Datadog, New Relic, Dynatrace, Grafana Cloud, Elastic            | 통합·관리 부담 최소, APM 풍부                                                                             | **비용**(데이터량 비례), 데이터 외부 전송, 폐쇄망 부적합 |

---

## 6. OpenTelemetry(OTel)의 부상 — 수집을 표준화하라

최근 가장 큰 흐름은 **OpenTelemetry로의 수렴**입니다. <cite index="25-1">CNCF가 OTel을 메트릭·로그·트레이스의 보편 표준으로 채택했고, OTel Collector는 DaemonSet 또는 eBPF 에이전트로 동작하며 Prometheus 엔드포인트 스크랩·컨테이너 로그 수집·스팬 수신을 모두 처리해 원하는 백엔드로 전송</cite>합니다.

- 채택 현황: <cite index="27-1">2025년 조사에서 약 48.5%가 이미 OpenTelemetry를 사용 중이고, 25.3%가 도입을 계획</cite>.
- 권장 패턴: <cite index="25-1">PromQL·Grafana를 선호하더라도 앞단에 OTel Collector를 두면, 오픈소스 저장소(Thanos·Loki·Tempo)와 상용 APM(Datadog·New Relic)에 동시에 보낼 수 있어 벤더 선택권·자동 계측·데이터 정제(스크럽) 지점을 확보</cite>한다는 것이 중론.

> 결론적으로 **"앱 계측은 OTel로, 백엔드는 자유롭게"** 가 미래 지향적입니다. 백엔드 교체 시 앱을 다시 계측할 필요가 없어집니다.

---

## 7. eBPF 기반 무계측(zero-code) 관측

코드 수정 없이 커널 레벨에서 텔레메트리를 뽑는 흐름도 빠르게 큽니다. <cite index="25-1">eBPF가 틈새 패킷 필터에서 관측성의 핵심 기술로 부상</cite>했습니다.

- **Grafana Beyla**: <cite index="30-1">eBPF 기반 자동 계측 도구로, 코드 변경 없이 앱 메트릭·트레이스를 캡처하며 여러 언어와 K8s 메타데이터를 지원</cite>.
- **Pixie / Cilium Hubble**: eBPF로 네트워크·서비스 레벨 가시성 제공.

> 레거시 앱이나 계측이 어려운 워크로드에 특히 유용합니다.

---

## 8. 선택 가이드

| 상황                                       | 권장                                                  |
| ------------------------------------------ | ----------------------------------------------------- |
| 클러스터 인프라 모니터링부터 빠르게        | **kube-prometheus-stack** (메트릭+대시보드+알림 즉시) |
| 메트릭·로그·트레이스 통합·상관 + 비용 절감 | **Grafana LGTM + OTel Collector**                     |
| 강력한 로그 검색/분석이 핵심               | **ELK/EFK** (또는 Loki와 병행)                        |
| 고카디널리티·장기 보존·멀티클러스터        | **VictoriaMetrics** 또는 **Thanos/Mimir**             |
| 운영 인력 최소화, 비용 감수 가능           | **상용 SaaS**(단, 폐쇄망/데이터 주권 제약 확인)       |
| 온프레미스·폐쇄망(데이터 외부 반출 불가)   | **오픈소스 자체호스팅**(Prometheus+LGTM)              |

권장 출발 조합(온프레미스 플랫폼 기준): **kube-prometheus-stack**으로 인프라 메트릭을 잡고 → **Loki + Tempo**로 로그·트레이스를 더하고 → 앱 계측은 **OTel**로 표준화 → **Grafana**에서 상관, **Alertmanager**로 알림.

---

## 9. 요약

- **메트릭**의 사실상 표준은 Prometheus(+장기보존이 필요하면 VictoriaMetrics/Thanos/Mimir), **로그**는 저비용·메트릭 상관의 Loki vs 강력 검색의 ELK, **트레이스**는 저비용·OTLP 친화의 Tempo vs 검색 강한 Jaeger.
- **Grafana**는 이 모든 축을 한 화면에서 상관시키는 시각화 레이어, **Alertmanager**는 알림 라우팅 담당.
- 가장 중요한 흐름은 **OpenTelemetry로의 수집 표준화**(Collector를 앞단에)와 **eBPF 무계측 관측**(Beyla 등)의 부상입니다.
- 스택 선택은 결국 **통합도·비용·운영 부담·데이터 주권(폐쇄망)** 의 균형 문제입니다.

> 한 줄 결론: 인프라는 kube-prometheus-stack으로 시작하고, 메트릭·로그·트레이스 통합은 Grafana LGTM에 OTel Collector를 앞세우는 구성이 현재 온프레미스 K8s 관측성의 가장 균형 잡힌 기본값입니다.
