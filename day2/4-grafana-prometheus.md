# kube-prometheus-stack: 모니터링 범위와 구성·설정 방법

> kube-prometheus-stack으로 모니터링을 구성할 때 **어디까지 볼 수 있는지(범위)** 와 **어떻게 설치·설정하는지** 를 정리합니다.

---

## 1. kube-prometheus-stack이란

prometheus-community가 관리하는 Helm 차트로, **Prometheus Operator를 중심으로 K8s 모니터링에 필요한 컴포넌트를 한 번에** 묶어 배포합니다.

| 컴포넌트                | 역할                                                          |
| ----------------------- | ------------------------------------------------------------- |
| **Prometheus Operator** | 아래 CRD를 감시하며 Prometheus/Alertmanager를 선언적으로 관리 |
| **Prometheus**          | 메트릭 수집(pull)·저장(TSDB)·쿼리(PromQL)·알림 평가           |
| **Alertmanager**        | 알림 라우팅·중복제거·억제·발송                                |
| **Grafana**             | 대시보드 시각화(기본 대시보드 다수 내장)                      |
| **node-exporter**       | 노드 하드웨어/OS 메트릭                                       |
| **kube-state-metrics**  | K8s 오브젝트 상태 메트릭                                      |
| 기본 룰/대시보드        | kubernetes-mixin 기반 알림 규칙·대시보드 자동 포함            |

```mermaid
flowchart TD
  subgraph OP["Prometheus Operator (CRD 감시)"]
    crd["Prometheus · Alertmanager<br/>ServiceMonitor · PodMonitor<br/>PrometheusRule · Probe"]
  end
  subgraph SCRAPE["수집 대상 (기본 제공)"]
    ne["node-exporter<br/>(노드)"]
    ksm["kube-state-metrics<br/>(K8s 오브젝트 상태)"]
    kubelet["kubelet/cAdvisor<br/>(컨테이너 사용량)"]
    cp["control plane<br/>(apiserver/scheduler/etcd...)"]
  end
  prom["Prometheus"]
  am["Alertmanager"]
  gf["Grafana"]

  crd --> prom
  ne --> prom
  ksm --> prom
  kubelet --> prom
  cp --> prom
  prom --> am
  prom --> gf
```

---

## 2. 모니터링 가능 범위

### 2.1 기본(설치만 하면) 커버되는 범위 ✅

| 범위                   | 무엇을 보나                                                                                        | 소스                          |
| ---------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------- |
| **노드/인프라**        | CPU·메모리·디스크·파일시스템·네트워크                                                              | node-exporter                 |
| **컨테이너 리소스**    | 파드/컨테이너 CPU·메모리 사용량·제한                                                               | kubelet/cAdvisor              |
| **K8s 오브젝트 상태**  | Deployment·Pod·ReplicaSet·StatefulSet·DaemonSet·Job·CronJob·PVC·ResourceQuota의 desired vs current | kube-state-metrics            |
| **컨트롤 플레인**      | API server, controller-manager, scheduler, etcd, kube-proxy, CoreDNS                               | 각 컴포넌트 메트릭 엔드포인트 |
| **모니터링 스택 자체** | Prometheus·Alertmanager·Grafana 자기 모니터링                                                      | self-scrape                   |

이 범위만으로도 "노드가 부족한가, 파드가 CrashLoop인가, 리소스 한도에 닿았나, etcd가 건강한가" 같은 **클러스터 인프라/상태**를 즉시 관측할 수 있습니다.

### 2.2 설정을 추가해야 커버되는 범위 ⚙️

| 범위                               | 필요한 작업                                                                |
| ---------------------------------- | -------------------------------------------------------------------------- |
| **애플리케이션 메트릭**            | 앱이 `/metrics`(Prometheus 포맷) 노출 + **ServiceMonitor/PodMonitor** 추가 |
| **커스텀 알림**                    | **PrometheusRule** 작성                                                    |
| **외부 엔드포인트 헬스(blackbox)** | blackbox-exporter + **Probe** CRD                                          |
| **장기 보존/멀티클러스터**         | remoteWrite(VictoriaMetrics/Mimir) 또는 Thanos 연동                        |

### 2.3 범위 밖 (kube-prometheus-stack이 다루지 않음) ❌

- **로그** → Loki/ELK 필요
- **분산 트레이스** → Tempo/Jaeger 필요
- **연속 프로파일링** → Pyroscope 필요
- (매니지드 K8s에서는 일부 컨트롤 플레인 컴포넌트가 스크랩 불가 — 온프레미스/RKE2에서는 대부분 접근 가능)

> 즉 **"메트릭 + 그것에 대한 알림 + 대시보드"** 가 핵심 범위이며, **앱 메트릭은 ServiceMonitor로 확장**, **로그·트레이스는 별도 스택**입니다.

---

## 3. Prometheus Operator가 제공하는 CRD

| CRD                    | 용도                                            |
| ---------------------- | ----------------------------------------------- |
| **Prometheus**         | Prometheus 인스턴스 정의                        |
| **Alertmanager**       | Alertmanager 인스턴스 정의                      |
| **ServiceMonitor**     | **Service** 기반 스크랩 대상 선언(가장 많이 씀) |
| **PodMonitor**         | **Pod** 기반 스크랩 대상 선언(Service 없이)     |
| **PrometheusRule**     | 알림/기록 규칙                                  |
| **Probe**              | blackbox(외부 엔드포인트) 모니터링              |
| **AlertmanagerConfig** | 네임스페이스 단위 알림 라우팅                   |
| **ScrapeConfig**       | 임의 스크랩 설정(추가 스크레이프)               |

이 선언적 CRD 덕분에 **YAML로 모니터링 대상을 GitOps(ArgoCD)** 처럼 관리할 수 있습니다.

---

## 4. 설치 및 핵심 설정

### 4.1 설치

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f values.yaml
```

### 4.2 핵심 values.yaml (요점만)

```yaml
# === Prometheus ===
prometheus:
  prometheusSpec:
    retention: 15d # 로컬 보존 기간
    retentionSize: "45GB"
    replicas: 2 # HA
    # 영구 저장 (앞서 구성한 NFS CSI StorageClass 활용 가능)
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          storageClassName: nfs-csi
          resources:
            requests:
              storage: 50Gi
    # 멀티클러스터 식별 라벨 (common/stg/dev 구분에 유용)
    externalLabels:
      cluster: stg
    # ⚠️ 가장 흔한 함정: 기본은 release 라벨이 붙은 ServiceMonitor만 수집.
    #    아래를 false로 두면 클러스터의 모든 ServiceMonitor를 수집.
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    # (선택) 장기 저장소로 원격 쓰기
    # remoteWrite:
    #   - url: http://victoria-metrics:8428/api/v1/write

# === Alertmanager ===
alertmanager:
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: nfs-csi
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 5Gi
  config:
    route:
      receiver: "slack"
      group_by: ["alertname", "namespace"]
      group_wait: 30s
      repeat_interval: 4h
    receivers:
      - name: "slack"
        slack_configs:
          - api_url: "<SLACK_WEBHOOK>"
            channel: "#alerts"

# === Grafana ===
grafana:
  adminPassword: "<change-me>"
  persistence:
    enabled: true
    storageClassName: nfs-csi
    size: 10Gi
  ingress:
    enabled: true
    hosts: ["grafana.example.com"]

# === 컨트롤 플레인 스크랩 (온프레미스/RKE2에서 활성) ===
kubeControllerManager:
  enabled: true
kubeScheduler:
  enabled: true
kubeEtcd:
  enabled: true
kubeProxy:
  enabled: true

# === 기본 exporter (보통 켜둠) ===
nodeExporter:
  enabled: true
kube-state-metrics:
  enabled: true
```

> 💡 **RKE2 등 온프레미스 주의점**: 컨트롤 플레인 컴포넌트가 `127.0.0.1`에만 바인딩되어 있으면 Prometheus가 스크랩하지 못합니다. 해당 컴포넌트가 `0.0.0.0`(또는 노드 IP)로 메트릭을 노출하도록 설정하거나, 차트의 endpoints 설정을 환경에 맞게 조정해야 합니다.

---

## 5. 애플리케이션 모니터링 추가하기

### 5.1 전제: 앱이 `/metrics`를 노출

앱이 Prometheus 포맷의 `/metrics` 엔드포인트를 제공하고, 그 포트가 Service에 정의돼 있어야 합니다.

### 5.2 ServiceMonitor 생성

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: my-ns
  labels:
    release: kube-prometheus-stack # selector를 release로 쓸 때 일치 필요
spec:
  selector:
    matchLabels:
      app: my-app # 대상 Service의 라벨
  namespaceSelector:
    matchNames: ["my-ns"]
  endpoints:
    - port: metrics # Service의 포트 '이름'
      path: /metrics
      interval: 30s
```

> ⚠️ **수집 안 될 때 1순위 점검**: Prometheus의 `serviceMonitorSelector`. 위 values에서 `serviceMonitorSelectorNilUsesHelmValues: false`로 했으면 라벨 무관하게 잡히고, 그렇지 않으면 ServiceMonitor에 `release: kube-prometheus-stack` 라벨이 있어야 합니다.

(Service가 없는 경우엔 **PodMonitor**를 사용)

### 5.3 커스텀 알림 (PrometheusRule)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-app-rules
  namespace: my-ns
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: my-app.rules
      rules:
        - alert: HighErrorRate
          expr: |
            sum(rate(http_requests_total{job="my-app",status=~"5.."}[5m]))
            / sum(rate(http_requests_total{job="my-app"}[5m])) > 0.05
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "my-app 5xx 에러율 5% 초과"
```

---

## 6. 검증

```bash
# Prometheus UI에서 타깃 확인
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090
#  → http://localhost:9090/targets  (모든 타깃이 UP인지)

# Grafana 접속
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80
#  → 기본 K8s 대시보드(노드/파드/워크로드) 자동 표시

# 내 앱이 수집되는지: Prometheus에서 쿼리
#  up{job="my-app"}  == 1
```

---

## 7. 확장 (범위 밖을 채우려면)

| 추가하려는 것           | 방법                                                     |
| ----------------------- | -------------------------------------------------------- |
| 외부 URL/포트 헬스 체크 | blackbox-exporter + `Probe` CRD                          |
| 로그                    | Loki + Alloy/Fluent Bit (Grafana에서 메트릭과 상관)      |
| 트레이스                | Tempo + OTel Collector                                   |
| 장기 보존·글로벌 쿼리   | remoteWrite → VictoriaMetrics/Mimir, 또는 Thanos sidecar |
| 멀티클러스터 통합 뷰    | 각 클러스터 `externalLabels` + 중앙 집계(Thanos/Mimir)   |

---

## 8. 요약

- **기본 범위**: 노드(node-exporter), 컨테이너 사용량(cAdvisor), K8s 오브젝트 상태(kube-state-metrics), 컨트롤 플레인, 스택 자체 — 설치만으로 **인프라/클러스터 상태 메트릭 + 기본 대시보드 + 기본 알림**이 즉시 동작.
- **확장 범위**: 앱이 `/metrics`를 노출하면 **ServiceMonitor/PodMonitor**로 애플리케이션 모니터링을 추가, **PrometheusRule**로 커스텀 알림.
- **범위 밖**: 로그·트레이스·프로파일은 별도(Loki/Tempo/Pyroscope).
- **설정 핵심 3가지**: ① 영구 저장(storageSpec)과 retention, ② `serviceMonitorSelectorNilUsesHelmValues: false`(수집 누락 방지), ③ 온프레미스 컨트롤 플레인 스크랩 활성화/바인딩 주소 확인.

> 한 줄 결론: kube-prometheus-stack은 "메트릭 기반의 클러스터·인프라 모니터링과 알림"을 즉시 제공하고, 애플리케이션 관측은 ServiceMonitor로 선언적으로 확장하는 구조입니다. 로그·트레이스까지 필요하면 Loki·Tempo를 더해 Grafana에서 통합하면 됩니다.
