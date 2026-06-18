# Monitoring

Helm repo 추가
```sh

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
```

Prometheus + Grafana 설치
```sh
cat > kps-values.yaml <<'EOF'
grafana:
  adminPassword: admin1234
  service:
    type: NodePort
    nodePort: 32000
  persistence:
    enabled: true
    type: pvc
    storageClassName: nfs-csi
    accessModes:
      - ReadWriteOnce
    size: 5Gi
  additionalDataSources:
    - name: Loki
      type: loki
      access: proxy
      url: http://loki.logging.svc:3100
      isDefault: false

prometheus:
  service:
    type: NodePort
    nodePort: 32090
  prometheusSpec:
    replicas: 1
    retention: 2d
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: nfs-csi
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 20Gi

alertmanager:
  service:
    type: NodePort
    nodePort: 32093
  alertmanagerSpec:
    replicas: 1
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: nfs-csi
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 2Gi
EOF
```

```sh
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f kps-values.yaml
```

httproute 설정
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: grafana
  namespace: monitoring
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
  hostnames:
    - grafana.{hostname}.mlops.baynex.kr
  rules:
    - backendRefs:
        - name: kube-prometheus-stack-grafana
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: prometheus
  namespace: monitoring
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
  hostnames:
    - prometheus.{hostname}.mlops.baynex.kr
  rules:
    - backendRefs:
        - name: kube-prometheus-stack-prometheus
          port: 9090
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: alertmanager
  namespace: monitoring
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
  hostnames:
    - alertmanager.{hostname}.mlops.baynex.kr
  rules:
    - backendRefs:
        - name: kube-prometheus-stack-alertmanager
          port: 9093
```

도메인 확인 후 접속 테스트
```sh
kubectl get httproute -n monitoring
```
# Logging
Helm repo 추가
```sh
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update grafana fluent
```

Loki 설치 - 교육용 SingleBinary + filesystem
```sh
cat > loki-values.yaml <<'EOF'
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
  schemaConfig:
    configs:
      - from: 2024-04-01
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h
  limits_config:
    retention_period: 24h

deploymentMode: SingleBinary

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    storageClass: nfs-csi
    size: 10Gi

read:
  replicas: 0
write:
  replicas: 0
backend:
  replicas: 0

chunksCache:
  enabled: false
resultsCache:
  enabled: false
gateway:
  enabled: false
lokiCanary:
  enabled: false
selfMonitoring:
  enabled: false
test:
  enabled: false
EOF
```

```sh
helm upgrade --install loki grafana/loki \
  -n logging --create-namespace \
  -f loki-values.yaml
```

Fluent Bit 설치 - 컨테이너 로그를 Loki로 전송
```sh
cat > fluent-bit-values.yaml <<'EOF'
config:
  inputs: |
    [INPUT]
        Name              tail
        Tag               kube.*
        Path              /var/log/containers/*.log
        multiline.parser  cri
        DB                /var/log/flb_kube.db
        Mem_Buf_Limit     10MB
        Skip_Long_Lines   On

  filters: |
    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_Tag_Prefix     kube.var.log.containers.
        Merge_Log           On
        Keep_Log            Off
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On

  outputs: |
    [OUTPUT]
        Name                   loki
        Match                  kube.*
        Host                   loki.logging.svc
        Port                   3100
        auto_kubernetes_labels on
        labels                 job=fluentbit
        line_format            json
EOF
```

```sh
helm upgrade --install fluent-bit fluent/fluent-bit \
  -n logging \
  -f fluent-bit-values.yaml
```

---
# Test
참고) 배포 후 로그 수집까지 약간의 시간이 소요됨

- Drill Down -> Logs
![Grafana Loki drilldown](./images/7-2-01-grafana-drilldown-loki.png)
- Explore -> Data Source Loki 변경 -> `job = fluentbit` 후 실행 
![Grafana Loki explore query](./images/7-2-02-grafana-explore-loki-query.png)
