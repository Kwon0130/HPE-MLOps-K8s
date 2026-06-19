# rke2-v1.35.5+rke2r2-rancher-prime-2.14.2-ubuntu-24.04.md

## KubeRay

```bash
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm repo update kuberay
helm search repo kuberay
```

### kuberay-operator

```bash
helm upgrade kuberay-operator kuberay/kuberay-operator \
  --version 1.6.1 \
  --install \
  --namespace kuberay-operator \
  --create-namespace
```

```bash
watch kubectl get all -n kuberay-operator

helm get values kuberay-operator -n kuberay-operator
```

### ray-cluster

```bash
helm upgrade ray-cluster kuberay/ray-cluster \
  --version 1.6.1 \
  --install \
  --namespace ray-cluster \
  --create-namespace \
  --set head.enableInTreeAutoscaling=true \
  --set head.resources.limits.cpu="2" \
  --set head.resources.limits.memory="8G" \
  --set head.resources.requests.cpu="2" \
  --set head.resources.requests.memory="8G" \
  --set worker.replicas=1 \
  --set worker.minReplicas=1 \
  --set worker.maxReplicas=3 \
  --set worker.resources.limits.cpu="2" \
  --set worker.resources.limits.memory="16G" \
  --set worker.resources.requests.cpu="2" \
  --set worker.resources.requests.memory="16G" \
  --set service.type="LoadBalancer"
```

```bash
watch kubectl get all -n ray-cluster

helm get values ray-cluster -n ray-cluster
```

- url : http://192.168.2.31:8265
- metrics : http://192.168.2.31:8080

## MinIO

- https://github.com/minio/minio/tree/master/helm/minio

```bash
helm repo add minio https://charts.min.io/
helm repo update minio
helm search repo minio
```

```bash
helm upgrade minio minio/minio \
    --version 5.4.0 \
    --install \
    --namespace minio \
    --create-namespace \
    --set mode=standalone \
    --set rootUser="rootuser" \
    --set rootPassword="rootpass123" \
    --set replicas=1 \
    --set persistence.size=50Gi \
    --set service.type=ClusterIP \
    --set consoleService.type=ClusterIP \
    --set resources.requests.memory=1Gi
```

```bash
cat << EOF | kubectl -n minio apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: minio-api-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "minio-api.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: minio
      port: 9000
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: minio-console-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "minio-console.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: minio-console
      port: 9001
EOF
```

```bash
watch kubectl get all -n minio

helm get values minio -n minio
```

### MinIO Console

- https://minio-console.mlops.baynex.kr
- Username : rootuser
- Password : rootpass123

### MinIO API

- https://minio-api.mlops.baynex.kr
- Buckets : mlflow
- Access Key : bIniepskVvNb3eaGuC67
- Secret Key : UyMznIqSEL0sjhTecWEgkYLYcKHkWDKvFojlRAgi

## MLflow

```bash
helm repo add community-charts https://community-charts.github.io/helm-charts
helm repo update community-charts
helm search repo community-charts
```

```bash
kubectl create namespace mlflow

cat <<EOF | kubectl -n mlflow apply -f -
---
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: mlflow-db-postgresql
spec:
  teamId: "mlflow"
  volume:
    size: 20Gi
  numberOfInstances: 3
  enableMasterLoadBalancer: false
  enableReplicaLoadBalancer: false
  allowedSourceRanges:
    - 0.0.0.0/0
  users:
    mlflow:
      - superuser
      - createdb
    mlflow_auth:
      - superuser
      - createdb
  databases:
    mlflow: mlflow
    mlflow_auth: mlflow_auth
  postgresql:
    version: "17"
EOF

watch kubectl get all -n mlflow
```

```bash
helm upgrade mlflow community-charts/mlflow \
  --version 1.8.5 \
  --install \
  --namespace mlflow \
  --create-namespace \
  --set service.type=ClusterIP \
  --set backendStore.databaseMigration=true \
  --set backendStore.postgres.enabled=true \
  --set backendStore.postgres.host=mlflow-db-postgresql \
  --set backendStore.postgres.port=5432 \
  --set backendStore.postgres.database=mlflow \
  --set backendStore.existingDatabaseSecret.name="mlflow.mlflow-db-postgresql.credentials.postgresql.acid.zalan.do" \
  --set backendStore.existingDatabaseSecret.usernameKey=username \
  --set backendStore.existingDatabaseSecret.passwordKey=password \
  --set artifactRoot.s3.enabled=true \
  --set artifactRoot.s3.bucket="mlflow" \
  --set artifactRoot.s3.awsAccessKeyId="bIniepskVvNb3eaGuC67" \
  --set artifactRoot.s3.awsSecretAccessKey="UyMznIqSEL0sjhTecWEgkYLYcKHkWDKvFojlRAgi" \
  --set auth.enabled=false \
  --set auth.adminUsername="admin" \
  --set auth.adminPassword="adminPassword" \
  --set auth.postgres.enabled=true \
  --set auth.postgres.host=mlflow-db-postgresql \
  --set auth.postgres.port=5432 \
  --set auth.postgres.database=mlflow_auth \
  --set auth.postgres.existingSecret.name="mlflow-auth.mlflow-db-postgresql.credentials.postgresql.acid.zalan.do" \
  --set auth.postgres.existingSecret.usernameKey=username \
  --set auth.postgres.existingSecret.passwordKey=password \
  --set extraEnvVars.MLFLOW_S3_ENDPOINT_URL="https://minio-api.mlops.baynex.kr" \
  --set extraEnvVars.MLFLOW_SERVER_DISABLE_SECURITY_MIDDLEWARE=true \
  --set ingress.enabled=false
```

```bash
cat << EOF | kubectl -n mlflow apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: mlflow-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "mlflow.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: mlflow
      port: 80
EOF
```

```bash
watch kubectl get all -n mlflow

helm get values mlflow -n mlflow
```

- url : https://mlflow.mlops.baynex.kr

## Airflow

```bash
helm repo add apache-airflow https://airflow.apache.org
helm repo update apache-airflow
helm search repo apache-airflow
```

```bash
helm pull apache-airflow/airflow \
  --version 1.22.0
```

```bash
kubectl create ns airflow

cat <<EOF | kubectl -n airflow apply -f -
---
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: airflow-db-postgresql
spec:
  teamId: "airflow"
  volume:
    size: 20Gi
  numberOfInstances: 3
  enableMasterLoadBalancer: false
  enableReplicaLoadBalancer: false
  allowedSourceRanges:
    - 0.0.0.0/0
  users:
    airflow:
      - superuser
      - createdb
  databases:
    airflow: airflow
  postgresql:
    version: "17"
EOF

export PASSWORD=$(kubectl get secret --namespace airflow airflow.airflow-db-postgresql.credentials.postgresql.acid.zalan.do -o jsonpath="{.data.password}" | base64 -d)

kubectl create secret generic airflow-db-url -n airflow \
  --from-literal=connection="postgresql://airflow:$PASSWORD@airflow-db-postgresql:5432/airflow"

kubectl create secret generic api-secret -n airflow \
  --from-literal="api-secret-key=$(python3 -c 'import secrets; print(secrets.token_hex(16))')"
```

#### Without gitSync

```bash
helm upgrade airflow apache-airflow/airflow \
  --version 1.22.0 \
  --install \
  --namespace airflow \
  --create-namespace \
  --set useStandardNaming=true \
  --set data.metadataSecretName="airflow-db-url" \
  --set apiSecretKeySecretName="api-secret" \
  --set createUserJob.useHelmHooks=false \
  --set createUserJob.applyCustomEnv=false \
  --set migrateDatabaseJob.useHelmHooks=false \
  --set migrateDatabaseJob.applyCustomEnv=false \
  --set pgbouncer.enabled=true \
  --set postgresql.enabled=false
```

```bash
cat << EOF | kubectl -n airflow apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: airflow-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "airflow.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: airflow-api-server
      port: 8080
EOF
```

```bash
watch kubectl get all -n airflow

helm get values airflow -n airflow
```

- url : https://airflow.mlops.baynex.kr
- id : admin
- pw : admin

## Loki

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update grafana
helm search repo grafana
```

```bash
helm upgrade loki grafana/loki \
  --version 7.0.0 \
  --install \
  --namespace loki \
  --create-namespace \
  --set global.dnsService="rke2-coredns-rke2-coredns" \
  --set deploymentMode="SingleBinary" \
  --set loki.auth_enabled=false \
  --set loki.commonConfig.replication_factor=1 \
  --set loki.storage.type="s3" \
  --set loki.schemaConfig.configs[0].from="2024-04-01" \
  --set loki.schemaConfig.configs[0].store="tsdb" \
  --set loki.schemaConfig.configs[0].object_store="s3" \
  --set loki.schemaConfig.configs[0].schema="v13" \
  --set loki.schemaConfig.configs[0].index.prefix="loki_index_" \
  --set loki.schemaConfig.configs[0].index.period="24h" \
  --set loki.pattern_ingester.enabled=true \
  --set gateway.enabled=true \
  --set singleBinary.replicas=1 \
  --set write.replicas=0 \
  --set read.replicas=0 \
  --set backend.replicas=0 \
  --set minio.enabled=true
```

```bash
watch kubectl get all -n loki

helm get values loki -n loki
```

## Fluent

```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update fluent
helm search repo fluent
```

```bash
helm upgrade fluent fluent/fluent-operator \
  --version 4.2.0 \
  --install \
  --namespace fluent \
  --create-namespace \
  --set containerRuntime=containerd \
  --set operator.resources.limits.memory=256Mi \
  --set operator.resources.requests.memory=128Mi
```

```bash
watch kubectl get all -n fluent

helm get values fluent -n fluent
```

### Fluent - 활용

> 주의 : 사전에 loki 가 배포되어 있어야 함.

```bash
cat <<'EOF' | kubectl apply -f -
---
apiVersion: fluentbit.fluent.io/v1alpha2
kind: ClusterOutput
metadata:
  name: loki
  labels:
    fluentbit.fluent.io/enabled: "true"
spec:
  match: "*"
  loki:
    host: loki-gateway.loki.svc.cluster.local
    port: 80
    labels:
      - job=fluentbit
      - namespace=$kubernetes['namespace_name']
      - container=$kubernetes['container_name']
    autoKubernetesLabels: "on"
EOF
```

## kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm search repo prometheus-community
```

```bash
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --version 86.2.3 \
  --install \
  --namespace kube-prometheus-stack \
  --create-namespace \
  --set grafana.additionalDataSources[0].name="Loki" \
  --set grafana.additionalDataSources[0].type="loki" \
  --set grafana.additionalDataSources[0].access="proxy" \
  --set grafana.additionalDataSources[0].url="http://loki-gateway.loki.svc.cluster.local" \
  --set grafana.additionalDataSources[0].jsonData.maxLines=1000 \
  --set extraManifests[0].apiVersion="gateway.networking.k8s.io/v1" \
  --set extraManifests[0].kind="HTTPRoute" \
  --set extraManifests[0].metadata.name="grafana-httproute" \
  --set extraManifests[0].metadata.namespace="kube-prometheus-stack" \
  --set extraManifests[0].spec.parentRefs[0].name="nginx-gateway" \
  --set extraManifests[0].spec.parentRefs[0].namespace="nginx-gateway" \
  --set extraManifests[0].spec.parentRefs[0].sectionName="https" \
  --set extraManifests[0].spec.hostnames[0]="grafana.mlops.baynex.kr" \
  --set extraManifests[0].spec.rules[0].matches[0].path.type="PathPrefix" \
  --set extraManifests[0].spec.rules[0].matches[0].path.value="/" \
  --set extraManifests[0].spec.rules[0].backendRefs[0].name="kube-prometheus-stack-grafana" \
  --set extraManifests[0].spec.rules[0].backendRefs[0].port=80
```

```bash
watch kubectl get all -n kube-prometheus-stack

helm get values kube-prometheus-stack -n kube-prometheus-stack
```

```bash
echo username : $(kubectl --namespace kube-prometheus-stack get secrets kube-prometheus-stack-grafana -o jsonpath="{.data.admin-user}" | base64 -d)
echo password : $(kubectl --namespace kube-prometheus-stack get secrets kube-prometheus-stack-grafana -o jsonpath="{.data.admin-password}" | base64 -d)
```

- url : https://grafana.mlops.baynex.kr
- id : admin
- pw : 2d5H2t6f591hmiIsoLQKn5eQv3zAY9ofhltHScPQ

## knative

### knative-operator

```bash
helm repo add knative-operator https://knative.github.io/operator
helm repo update knative-operator
helm search repo knative-operator
```

```bash
helm upgrade knative-operator knative-operator/knative-operator \
  --version v1.22.2 \
  --install \
  --namespace knative-operator \
  --create-namespace
```

```bash
watch kubectl get all -n knative-operator

helm get values knative-operator -n knative-operator
```

### knative-serving - 설치

```bash
kubectl create namespace knative-serving

cat <<EOF | kubectl -n knative-serving apply -f -
apiVersion: operator.knative.dev/v1beta1
kind: KnativeServing
metadata:
  name: knative-serving
spec:
  ingress:
    kourier:
      enabled: true
      service-type: LoadBalancer
      service-load-balancer-ip: "192.168.2.35"
  config:
    network:
      ingress-class: "kourier.ingress.networking.knative.dev"
    domain:
      knative.baynex.kr: ""
    autoscaler:
      stable-window: "60s"
EOF

watch kubectl get all -n knative-serving
```

### knative-serving - 테스트

```bash
kubectl create namespace test

cat <<EOF | kubectl -n test apply -f -
---
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: nginx
spec:
  template:
    spec:
      containers:
      - image: nginx
        name: nginx
        ports:
        - containerPort: 80
EOF

watch kubectl get all -n test

kubectl get routes.serving.knative.dev -n test
# NAME    URL                                   READY   REASON
# nginx   http://nginx.test.knative.baynex.kr   True
```

## KServe

### KServe CRDs

```bash
helm upgrade kserve-crd oci://ghcr.io/kserve/charts/kserve-crd \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --create-namespace
```

```bash
kubectl get crd | grep serving.kserve.io
# clusterservingruntimes.serving.kserve.io                          2026-06-19T01:59:37Z
# clusterstoragecontainers.serving.kserve.io                        2026-06-19T01:59:37Z
# inferencegraphs.serving.kserve.io                                 2026-06-19T01:59:37Z
# inferenceservices.serving.kserve.io                               2026-06-19T01:59:37Z
# servingruntimes.serving.kserve.io                                 2026-06-19T01:59:37Z
# trainedmodels.serving.kserve.io                                   2026-06-19T01:59:37Z
```

### KServe Resources

> knative 사전 배포 필요, 도메인 관련은 knative 에서 관장.

```bash
helm upgrade kserve-resources oci://ghcr.io/kserve/charts/kserve-resources \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --create-namespace \
  --set kserve.controller.deploymentMode=Knative \
  --set kserve.controller.gateway.disableIstioVirtualHost=true \
  --set kserve.controller.gateway.ingressGateway.gateway="knative-serving/knative-ingress-gateway" \
  --set kserve.controller.gateway.ingressGateway.className="kourier.ingress.networking.knative.dev" \
  --wait
```

### KServe Runtime Configs

```bash
helm upgrade kserve-runtime-configs oci://ghcr.io/kserve/charts/kserve-runtime-configs \
  --version v0.19.0 \
  --install \
  --namespace kserve \
  --create-namespace \
  --set kserve.servingruntime.enabled=true \
  --set kserve.llmisvcConfigs.enabled=false

watch kubectl get all -n kserve
```

### Test - Predictive Inference Service

```bash
kubectl create namespace kserve-test

kubectl apply -n kserve-test -f - <<EOF
---
apiVersion: "serving.kserve.io/v1beta1"
kind: "InferenceService"
metadata:
  name: "sklearn-iris"
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
      resources:
        requests:
          cpu: "100m"
          memory: "512Mi"
        limits:
          cpu: "1"
          memory: "1Gi"
    minReplicas: 0
EOF
```

```bash
watch kubectl get all -n kserve-test

kubectl get inferenceservices -n kserve-test
# NAME           URL                                                           READY   PREV   LATEST   PREVROLLEDOUTREVISION   LATESTREADYREVISION            AGE
# sklearn-iris   http://sklearn-iris-predictor.kserve-test.knative.baynex.kr   True           100                              sklearn-iris-predictor-00001   2m50s
```

```bash
cat <<EOF > "./iris-input.json"
{
  "instances": [
    [6.8,  2.8,  4.8,  1.4],
    [6.0,  3.4,  4.5,  1.6]
  ]
}
EOF

curl \
  -H "Content-Type: application/json" \
  -d @./iris-input.json \
  http://sklearn-iris-predictor.kserve-test.knative.baynex.kr/v1/models/sklearn-iris:predict
```

---

[목차로 돌아가기](./training-day1.md)
