# Loki + Fluent Bit 로깅: 로깅 범위와 구성·설정 방법

> Loki + Fluent Bit으로 로깅을 구성할 때 **어디까지 수집 가능한지(범위)** 와 **어떻게 설치·설정하는지** 를 정리합니다. (앞서 다룬 kube-prometheus-stack 메트릭 구성과 짝을 이루는 로깅 구성입니다.)

---

## 1. 구조와 역할

| 컴포넌트              | 역할                                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Fluent Bit**        | 노드마다 DaemonSet으로 동작하는 **경량 로그 수집기**. 컨테이너 로그를 tail → K8s 메타데이터로 강화 → Loki로 전송 |
| **Loki**              | 로그를 **라벨만 인덱싱**하고 본문은 압축해 **오브젝트 스토리지**에 저장. LogQL로 조회                            |
| **오브젝트 스토리지** | 청크/인덱스 저장(S3/GCS/Azure 또는 온프레미스 **MinIO**)                                                         |
| **Grafana**           | LogQL로 검색·시각화(메트릭/트레이스와 동일 UI)                                                                   |

```mermaid
flowchart LR
  subgraph NODE["각 노드"]
    logs["/var/log/containers/*.log<br/>(파드 stdout/stderr)"]
    fb["Fluent Bit (DaemonSet)<br/>tail → k8s 메타 강화 → 전송"]
  end
  loki["Loki<br/>(라벨만 인덱싱)"]
  obj["오브젝트 스토리지<br/>(MinIO / S3)"]
  gf["Grafana (LogQL)"]

  logs --> fb --> loki
  loki --> obj
  loki --> gf
```

> 핵심 원리: K8s에서 컨테이너가 **stdout/stderr로 출력한 로그**는 노드의 `/var/log/containers/`에 파일로 남습니다. Fluent Bit DaemonSet이 노드마다 이를 읽어 수집하는 **노드 레벨 로깅 에이전트** 패턴입니다.

---

## 2. 로깅 가능 범위

### 2.1 기본으로 수집되는 범위 ✅

| 범위                          | 내용                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------- |
| **모든 파드의 stdout/stderr** | 네임스페이스·노드 전반의 컨테이너 로그(애플리케이션 로그의 표준 경로)        |
| **K8s 메타데이터**            | namespace, pod, container, node, labels/annotations로 라벨 강화 → LogQL 필터 |
| **노드/시스템 로그(선택)**    | `/var/log` 또는 systemd journal(kubelet·containerd 등) 입력 추가 시          |

12-factor 원칙대로 **앱이 stdout/stderr로 로그를 내보내면** 별도 설정 없이 거의 모든 애플리케이션 로그가 수집됩니다.

### 2.2 추가 설정이 필요한 범위 ⚙️

| 범위                            | 필요한 작업                                                                                         |
| ------------------------------- | --------------------------------------------------------------------------------------------------- |
| **컨테이너 내부 파일 로그**     | 앱이 stdout이 아니라 **파일에만** 기록하면 미수집 → stdout으로 리다이렉트하거나 **사이드카**로 tail |
| **멀티라인 로그(스택트레이스)** | Fluent Bit **multiline 파서** 설정                                                                  |
| **K8s 감사 로그(audit)**        | 컨트롤 플레인 노드의 audit 파일을 tail하도록 입력 추가                                              |
| **구조화(파싱)**                | JSON/정규식 파서로 필드 추출(`Merge_Log` 등)                                                        |

### 2.3 범위 밖 ❌

- **메트릭** → Prometheus(kube-prometheus-stack)
- **분산 트레이스** → Tempo/Jaeger
- **고카디널리티 라벨 기반 임의 전문 검색** → Loki는 라벨로 좁힌 뒤 grep 방식(ES만큼의 전문 검색은 아님)

> 즉 범위는 **"클러스터 전체 컨테이너 로그 + K8s 메타 라벨 + (선택) 시스템 로그"** 이며, 파일 전용 로그·멀티라인·감사 로그는 설정으로 확장합니다.

---

## 3. 설치 및 구성

전체 순서: **① 오브젝트 스토리지(MinIO 등) → ② Loki → ③ Fluent Bit → ④ Grafana 데이터소스 → ⑤ 검증.**

### 3.1 Loki 설치

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install loki grafana/loki -n logging --create-namespace -f loki-values.yaml
```

**loki-values.yaml** (온프레미스: SingleBinary + MinIO 오브젝트 스토리지 예시)

```yaml
loki:
  auth_enabled: false
  # 인덱스 스키마(최신은 TSDB 권장)
  schemaConfig:
    configs:
      - from: "2024-01-01"
        store: tsdb
        object_store: s3
        schema: v13
        index:
          prefix: index_
          period: 24h
  storage:
    type: s3
    bucketNames:
      chunks: loki-chunks
      ruler: loki-ruler
    s3:
      endpoint: http://minio.logging.svc:9000 # 온프레미스 MinIO
      accessKeyId: <ACCESS_KEY>
      secretAccessKey: <SECRET_KEY>
      s3ForcePathStyle: true
      insecure: true
  limits_config:
    retention_period: 744h # 보존 31일
    reject_old_samples: true

# 배포 모드: 소규모는 SingleBinary, 중대규모는 SimpleScalable(read/write/backend)
deploymentMode: SingleBinary
singleBinary:
  replicas: 1
  persistence:
    enabled: true
    storageClass: nfs-csi # 앞서 구성한 CSI StorageClass 재활용
    size: 50Gi
# SingleBinary 사용 시 분산 모드 컴포넌트는 비활성화
read: { replicas: 0 }
write: { replicas: 0 }
backend: { replicas: 0 }
```

> 배포 모드: **SingleBinary**(단일 프로세스, 소~중규모) / **Simple Scalable**(read·write·backend 분리, 중~대규모) / **Microservices**(완전 분산, 대규모). 온프레미스 시작은 보통 SingleBinary 또는 Simple Scalable이 적절합니다. 차트 버전에 따라 키 구조가 다를 수 있으니 사용 차트 버전의 values를 확인하세요.

### 3.2 Fluent Bit 설치 및 설정

```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm install fluent-bit fluent/fluent-bit -n logging -f fluent-bit-values.yaml
```

**fluent-bit-values.yaml** (컨테이너 로그 tail → k8s 강화 → Loki 출력)

```yaml
# DaemonSet으로 모든 노드에 배포 (기본값)
config:
  inputs: |
    [INPUT]
        Name              tail
        Tag               kube.*
        Path              /var/log/containers/*.log
        multiline.parser  cri          # CRI(containerd) 로그 멀티라인 처리
        DB                /var/log/flb_kube.db   # 오프셋 추적(재시작 시 중복/유실 방지)
        Mem_Buf_Limit     10MB
        Skip_Long_Lines   On

  filters: |
    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_Tag_Prefix     kube.var.log.containers.
        Merge_Log           On          # JSON 로그 본문 파싱·병합
        Keep_Log            Off
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On          # 파드 어노테이션으로 제외 가능

  outputs: |
    [OUTPUT]
        Name                   loki
        Match                  kube.*
        Host                   loki.logging.svc    # Loki 서비스명(모드별 상이)
        Port                   3100
        # K8s 메타데이터를 Loki 라벨로 자동 매핑
        auto_kubernetes_labels on
        labels                 job=fluentbit
        line_format            json
```

> ⚠️ **Host 주의**: Loki 서비스명은 배포 모드에 따라 다릅니다(SingleBinary는 보통 `loki`, Simple Scalable은 `loki-gateway`). 설치 후 `kubectl -n logging get svc`로 실제 서비스명을 확인해 맞추세요.

### 3.3 라벨 카디널리티 규율 (가장 중요한 운영 원칙)

Loki는 라벨로 색인하므로, 라벨은 **낮은 카디널리티**만 사용해야 합니다.

| 좋은 라벨(저카디널리티)                                 | 피해야 할 라벨(고카디널리티)                          |
| ------------------------------------------------------- | ----------------------------------------------------- |
| `namespace`, `app`, `container`, `pod`, `node`, `level` | `request_id`, `user_id`, `trace_id`, `ip`, 타임스탬프 |

가변·고유 값은 **라벨이 아니라 로그 본문**에 두고, 조회 시 LogQL 필터(`|= "request_id=..."`)로 찾습니다. 라벨 폭증은 Loki 성능·비용 악화의 1순위 원인입니다.

### 3.4 Grafana에 Loki 데이터소스 추가

이미 kube-prometheus-stack의 Grafana가 있다면, 그 values에 데이터소스를 추가하면 메트릭과 한 곳에서 봅니다.

```yaml
# kube-prometheus-stack의 grafana 섹션
grafana:
  additionalDataSources:
    - name: Loki
      type: loki
      url: http://loki.logging.svc:3100
      access: proxy
```

---

## 4. 검증

```bash
# Fluent Bit가 모든 노드에서 동작하는지 (DaemonSet)
kubectl -n logging get pods -l app.kubernetes.io/name=fluent-bit -o wide

# Loki 동작 확인
kubectl -n logging get pods -l app.kubernetes.io/name=loki

# Grafana → Explore → 데이터소스 Loki 선택 → LogQL 실행 예:
#   {namespace="default"}
#   {app="my-app"} |= "error"
#   {namespace="prod", container="api"} | json | level="error"
```

---

## 5. 확장·고급 설정

| 하고 싶은 것                   | 방법                                                                        |
| ------------------------------ | --------------------------------------------------------------------------- |
| 파일에만 기록하는 앱 로그 수집 | 앱 컨테이너 옆 **사이드카**가 파일 tail → stdout 또는 직접 전송             |
| 멀티라인 스택트레이스 묶기     | Fluent Bit `multiline.parser`(예: java, go) 커스터마이즈                    |
| 특정 파드 로그 제외            | 파드에 `fluentbit.io/exclude: "true"` 어노테이션 + `K8S-Logging.Exclude On` |
| 본문 구조화                    | `Merge_Log On` + 파서로 JSON/정규식 필드 추출                               |
| 로그→메트릭                    | Loki 룰러로 LogQL 기반 메트릭/알림 생성(예: 에러 로그율 알림)               |
| 메트릭·트레이스 상관           | Grafana에서 Loki↔Prometheus↔Tempo 라벨로 점프(LGTM 통합)                    |
| 보존/정리                      | Loki `retention_period` + compactor로 만료 청크 정리                        |

---

## 6. 요약

- **로깅 범위**: 설치만으로 **클러스터 전체 파드의 stdout/stderr + K8s 메타 라벨**을 수집. 파일 전용 로그·멀티라인·감사 로그·구조화는 설정으로 확장. 메트릭/트레이스는 범위 밖(별도 스택).
- **구성 순서**: 오브젝트 스토리지(MinIO) → Loki(스키마 TSDB·보존·배포 모드) → Fluent Bit(tail+kubernetes 필터+loki 출력) → Grafana 데이터소스 → 검증.
- **운영 핵심 3가지**: ① 라벨은 **저카디널리티**만(가변 값은 본문+LogQL 필터), ② Fluent Bit `DB`로 오프셋 추적해 재시작 시 중복/유실 방지, ③ 오브젝트 스토리지 + retention/compactor로 비용·보존 관리.

> 한 줄 결론: Fluent Bit DaemonSet이 노드마다 컨테이너 stdout 로그를 K8s 메타로 강화해 Loki로 보내고, Loki는 라벨만 색인해 저비용으로 저장하며, Grafana에서 메트릭과 함께 상관 조회합니다. kube-prometheus-stack(메트릭)과 합치면 LGTM 형태의 통합 관측성이 완성됩니다.
