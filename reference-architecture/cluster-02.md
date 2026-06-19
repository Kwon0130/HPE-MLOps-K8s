# rke2-v1.35.5+rke2r2-rancher-prime-2.14.2-ubuntu-24.04.md

## NFS

### NFS Server

```bash
sudo apt update
sudo apt install nfs-common nfs-kernel-server -y

sudo mkdir -p /mnt/nfs
sudo chmod -R 777 /mnt/nfs

echo "/mnt/nfs 192.168.2.0/24(rw,sync,no_root_squash,no_subtree_check)" | sudo tee -a /etc/exports

sudo systemctl restart nfs-server

showmount -e 192.168.2.19
```

### Install csi-driver-nfs

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update csi-driver-nfs
helm search repo csi-driver-nfs
```

```bash
helm upgrade csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --version 4.13.2 \
  --install \
  --namespace csi-driver-nfs \
  --create-namespace \
  --set storageClasses[0].name="nfs-delete" \
  --set-string storageClasses[0].annotations."storageclass\.kubernetes\.io/is-default-class"="true" \
  --set storageClasses[0].parameters.server="192.168.2.19" \
  --set storageClasses[0].parameters.share="/mnt/nfs" \
  --set storageClasses[0].reclaimPolicy="Delete" \
  --set storageClasses[0].volumeBindingMode="Immediate" \
  --set storageClasses[0].mountOptions[0]="nfsvers=4.1" \
  --set storageClasses[1].name="nfs-retain" \
  --set storageClasses[1].parameters.server="192.168.2.19" \
  --set storageClasses[1].parameters.share="/mnt/nfs" \
  --set storageClasses[1].reclaimPolicy="Retain" \
  --set storageClasses[1].volumeBindingMode="Immediate" \
  --set storageClasses[1].mountOptions[0]="nfsvers=4.1"
```

```bash
watch kubectl get all -n csi-driver-nfs

helm get values csi-driver-nfs -n csi-driver-nfs
```

## redis-operator

```bash
helm repo add redis-operator https://spotahome.github.io/redis-operator
helm repo update redis-operator
helm search repo redis-operator
```

```bash
helm upgrade redis-operator redis-operator/redis-operator \
  --version 3.2.9 \
  --install \
  --namespace redis-operator \
  --create-namespace
```

```bash
watch kubectl get all -n redis-operator

helm get values redis-operator -n redis-operator
```

## postgres-operator

```bash
helm repo add postgres-operator-charts https://opensource.zalando.com/postgres-operator/charts/postgres-operator
helm repo update postgres-operator-charts
helm search repo postgres-operator-charts
```

```bash
helm upgrade postgres-operator postgres-operator-charts/postgres-operator \
  --version 1.15.1 \
  --install \
  --namespace postgres-operator \
  --create-namespace
```

```bash
watch kubectl get all -n postgres-operator

helm get values postgres-operator -n postgres-operator
```

## Keycloak

### postgres

```bash
kubectl create namespace keycloak

cat <<EOF | kubectl -n keycloak apply -f -
---
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: keycloak-db-postgresql
spec:
  teamId: "keycloak"
  volume:
    size: 20Gi
  numberOfInstances: 3
  enableMasterLoadBalancer: false
  enableReplicaLoadBalancer: false
  allowedSourceRanges:
    - 0.0.0.0/0
  users:
    keycloak:
    - superuser
    - createdb
  databases:
    keycloak: keycloak
  postgresql:
    version: "17"
EOF

watch kubectl get all -n keycloak
```

### with tls - Yaml

```yaml
cat <<EOF | kubectl -n keycloak apply -f -
---
apiVersion: v1
kind: Service
metadata:
  name: keycloak
  labels:
    app: keycloak
spec:
  ports:
    - protocol: TCP
      port: 8080
      targetPort: http
      name: http
  selector:
    app: keycloak
  type: ClusterIP
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: keycloak
  name: keycloak-discovery
spec:
  selector:
    app: keycloak
  clusterIP: None
  type: ClusterIP
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: keycloak-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "keycloak.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: keycloak
      port: 8080
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: keycloak
  labels:
    app: keycloak
spec:
  serviceName: keycloak-discovery
  replicas: 2
  selector:
    matchLabels:
      app: keycloak
  template:
    metadata:
      labels:
        app: keycloak
    spec:
      containers:
        - name: keycloak
          image: quay.io/keycloak/keycloak:26.6.3
          args: ["start"]
          env:
            - name: KC_BOOTSTRAP_ADMIN_USERNAME
              value: "admin"
            - name: KC_BOOTSTRAP_ADMIN_PASSWORD
              value: "admin"
            - name: KC_PROXY_HEADERS
              value: "xforwarded"
            - name: KC_HTTP_ENABLED
              value: "true"
            - name: KC_HOSTNAME_STRICT
              value: "false"
            - name: KC_HEALTH_ENABLED
              value: "true"
            - name: 'KC_CACHE'
              value: 'ispn'
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
            - name: JAVA_OPTS_APPEND
              value: '-Djgroups.bind.address=\$(POD_IP)'
            - name: 'KC_DB_URL_DATABASE'
              value: 'keycloak'
            - name: 'KC_DB_URL_HOST'
              value: 'keycloak-db-postgresql'
            - name: 'KC_DB'
              value: 'postgres'
            - name: 'KC_DB_PASSWORD'
              valueFrom:
                secretKeyRef:
                  name: keycloak.keycloak-db-postgresql.credentials.postgresql.acid.zalan.do
                  key: password
            - name: 'KC_DB_USERNAME'
              valueFrom:
                secretKeyRef:
                  name: keycloak.keycloak-db-postgresql.credentials.postgresql.acid.zalan.do
                  key: username
          ports:
            - name: http
              containerPort: 8080
          startupProbe:
            httpGet:
              path: /health/started
              port: 9000
            periodSeconds: 1
            failureThreshold: 600
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 9000
            periodSeconds: 10
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /health/live
              port: 9000
            periodSeconds: 10
            failureThreshold: 3
          resources:
            limits:
              cpu: 2000m
              memory: 2000Mi
            requests:
              cpu: 500m
              memory: 1700Mi
EOF

watch kubectl get all -n keycloak
```

- https://keycloak.mlops.baynex.kr
- id : admin
- pw : admin

## argo-cd

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm search repo argo
```

1. Realm 변경 -> mlops
2. Clients 메뉴에서 client 생성
   1. Client ID: argocd
   2. Client authentication: On
   3. Valid redirect URIs : https://argocd.mlops.baynex.kr/auth/callback 입력 후 Save
   4. Credentials 탭에서 Client Secret 확인

```bash
tee argo-values.yaml <<EOF
configs:
  # Keycloak OIDC 연동 설정
  cm:
    url: "https://argocd.mlops.baynex.kr"
    oidc.config: |
      name: Keycloak
      issuer: https://keycloak.mlops.baynex.kr/realms/mlops
      clientID: argocd
      clientSecret: OPj0u7687ch690ogngFJ6cFNLhy8cv1L
      requestedScopes: ["openid", "profile", "email", "groups"]

  # Keycloak 그룹별 ArgoCD 권한 설정 (RBAC)
  rbac:
    policy.csv: |
      # 예시: Keycloak의 'admin' 그룹에 속한 사용자에게 ArgoCD 어드민 권한 부여
      g, /admin, role:admin
    policy.default: role:readonly # 기본 권한은 읽기 전용으로 설정
EOF
```

```bash
helm upgrade argocd argo/argo-cd \
  --version 9.5.21 \
  --install \
  --namespace argocd \
  --create-namespace \
  --set global.domain="argocd.mlops.baynex.kr" \
  --set configs.params."server\.insecure"=true \
  --set server.httproute.enabled=true \
  --set server.httproute.parentRefs[0].name="nginx-gateway" \
  --set server.httproute.parentRefs[0].namespace="nginx-gateway" \
  --set server.httproute.parentRefs[0].sectionName="https" \
  --set server.httproute.hostnames[0]="argocd.mlops.baynex.kr" \
  -f argo-values.yaml
```

```bash
watch kubectl get all -n argocd

helm get values argocd -n argocd
```

```bash
echo Username: admin
echo Password: $(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
```

- https://argocd.mlops.baynex.kr
- id : admin
- pw : gOmPBz7IuEQvdAVY

- Keycloak 테스트 계정
- id : argocd-admin
- pw : argocd-admin

## gitlab

### redis

```bash
kubectl create namespace gitlab

cat <<EOF | kubectl -n gitlab apply -f -
apiVersion: databases.spotahome.com/v1
kind: RedisFailover
metadata:
  name: redisfailover
spec:
  sentinel:
    replicas: 3
    resources:
      requests:
        cpu: 100m
      limits:
        memory: 100Mi
  redis:
    replicas: 3
    resources:
      requests:
        cpu: 100m
        memory: 100Mi
      limits:
        cpu: 400m
        memory: 500Mi
EOF

watch kubectl get all -n gitlab
```

### postgres

```bash
cat <<EOF | kubectl -n gitlab apply -f -
---
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: gitlab-db-postgresql
spec:
  teamId: "gitlab"
  volume:
    size: 20Gi
  numberOfInstances: 3
  enableMasterLoadBalancer: false
  enableReplicaLoadBalancer: false
  allowedSourceRanges:
    - 0.0.0.0/0
  users:
    gitlab:
    - superuser
    - createdb
  databases:
    gitlab: gitlab
  postgresql:
    version: "17"
EOF

watch kubectl get all -n gitlab
```

### with Keycloak

1. Realm 변경 -> mlops
2. Clients 메뉴에서 client 생성
   1. Client ID: gitlab
   2. Client authentication: On
   3. Valid redirect URIs : https://gitlab.mlops.baynex.kr/users/auth/openid_connect/callback 입력 후 Save
   4. Credentials 탭에서 Client Secret 확인

```bash
cat <<EOF | kubectl -n gitlab apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-keycloak-oauth2
stringData:
  provider: |
    name: "openid_connect"
    label: "Openid Connect"
    args:
      name: "openid_connect"
      scope: ["openid","profile","email"]
      response_type: "code"
      issuer: "https://keycloak.mlops.baynex.kr/realms/mlops"
      discovery: true
      client_auth_method: "query"
      uid_field: "preferred_username"
      send_scope_to_token_endpoint: "true"
      pkce: true
      client_options:
        identifier: "gitlab"
        secret: "bx4zzNaRtIC3NSFgwtdXdXMsbhoLceBA"
        redirect_uri: "https://gitlab.mlops.baynex.kr/users/auth/openid_connect/callback"
EOF
```

### gitlab

```bash
helm repo add gitlab https://charts.gitlab.io/
helm repo update gitlab
helm search repo gitlab
```

```bash
cat << EOF | kubectl -n gitlab apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gitlab-gateway
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  gatewayClassName: nginx
  listeners:
  - name: http-default
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
  - name: gitlab-web
    port: 443
    protocol: HTTPS
    hostname: gitlab.mlops.baynex.kr
    allowedRoutes:
      namespaces:
        from: Same
    tls:
      certificateRefs:
      - group: ""
        kind: Secret
        name: gitlab-tls
      mode: Terminate
  - name: registry-web
    port: 443
    protocol: HTTPS
    hostname: registry.mlops.baynex.kr
    allowedRoutes:
      namespaces:
        from: Same
    tls:
      certificateRefs:
      - group: ""
        kind: Secret
        name: registry-tls
      mode: Terminate
  - name: kas-web
    port: 443
    protocol: HTTPS
    hostname: kas.mlops.baynex.kr
    allowedRoutes:
      namespaces:
        from: Same
    tls:
      certificateRefs:
      - group: ""
        kind: Secret
        name: kas-tls
      mode: Terminate
  - name: minio-web
    port: 443
    protocol: HTTPS
    hostname: minio.mlops.baynex.kr
    allowedRoutes:
      namespaces:
        from: Same
    tls:
      certificateRefs:
      - group: ""
        kind: Secret
        name: minio-tls
      mode: Terminate
  - name: gitlab-ssh
    port: 22
    protocol: TCP
    allowedRoutes:
      namespaces:
        from: Same
EOF
```

```bash
helm upgrade gitlab gitlab/gitlab \
  --version 9.11.6 \
  --install \
  --namespace gitlab \
  --create-namespace \
  --set global.edition="ce" \
  --set global.hosts.domain="mlops.baynex.kr" \
  --set global.hosts.https=true \
  --set global.gatewayApi.enabled=true \
  --set global.gatewayApi.gatewayRef.name="gitlab-gateway" \
  --set global.gatewayApi.gatewayRef.namespace="gitlab" \
  --set global.ingress.configureCertmanager=false \
  --set global.ingress.enabled=false \
  --set global.psql.host="gitlab-db-postgresql.gitlab.svc.cluster.local" \
  --set global.psql.port=5432 \
  --set global.psql.username="gitlab" \
  --set global.psql.database="gitlab" \
  --set global.psql.password.useSecret="true" \
  --set global.psql.password.secret="gitlab.gitlab-db-postgresql.credentials.postgresql.acid.zalan.do" \
  --set global.psql.password.key="password" \
  --set global.redis.auth.enabled=false \
  --set global.redis.host="mymaster" \
  --set global.redis.port=6379 \
  --set global.redis.sentinels[0].host="rfs-redisfailover.gitlab.svc.cluster.local" \
  --set global.redis.sentinels[0].port=26379 \
  --set global.appConfig.omniauth.enabled=true \
  --set global.appConfig.omniauth.allowSingleSignOn[0]="openid_connect" \
  --set global.appConfig.omniauth.blockAutoCreatedUsers=false \
  --set global.appConfig.omniauth.providers[0].secret="gitlab-keycloak-oauth2" \
  --set global.appConfig.omniauth.providers[0].key="provider" \
  --set installCertmanager=false \
  --set certmanager.installCRDs=false \
  --set nginx-ingress.enabled=false \
  --set prometheus.install=false \
  --set redis.install=false \
  --set postgresql.install=false \
  --set gitlab-runner.install=true
```

```bash
watch kubectl get all -n gitlab

helm get values gitlab -n gitlab
```

```bash
echo Username : root
echo Password : $(kubectl get secret --namespace gitlab gitlab-gitlab-initial-root-password -o jsonpath="{.data.password}" | base64 -d)
```

- https://gitlab.mlops.baynex.kr
- id : root
- pw : B4iq231Nh9MBR58S4gV9c03LO4lwKMnKc000Mr3OShsKkuj9FqEFkr4pFFmkc5uQ
