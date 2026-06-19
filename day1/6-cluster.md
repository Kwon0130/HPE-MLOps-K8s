# rke2-v1.35.5+rke2r2-rancher-prime-2.14.2-ubuntu-24.04.md

## VM 정보

|      Name       |      OS      |      IP      |   ID   |    PW    |
| :-------------: | :----------: | :----------: | :----: | :------: |
| mlops-bootstrap | ubuntu 24.04 | 192.168.2.19 | ubuntu | hpetrain |
| mlops-master-1  | ubuntu 24.04 | 192.168.2.21 | ubuntu | hpetrain |
| mlops-master-2  | ubuntu 24.04 | 192.168.2.22 | ubuntu | hpetrain |
| mlops-master-3  | ubuntu 24.04 | 192.168.2.23 | ubuntu | hpetrain |
| mlops-worker-1  | ubuntu 24.04 | 192.168.2.24 | ubuntu | hpetrain |
| mlops-worker-2  | ubuntu 24.04 | 192.168.2.25 | ubuntu | hpetrain |

## 기본 환경 구성 - 모든 노드

- ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.21~26

### For UBUNTU

NTP service 확인

```bash
timedatectl
```

방화벽 확인

```bash
sudo systemctl status ufw
sudo systemctl disable --now ufw
```

## Install RKE2 & Create K8s Node

### Install RKE2 - Online

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.21~23

```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_VERSION=v1.35.5+rke2r2 INSTALL_RKE2_TYPE="server" sh -
sudo systemctl enable rke2-server.service
```

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.24~25

```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_VERSION=v1.35.5+rke2r2 INSTALL_RKE2_TYPE="agent" sh -
sudo systemctl enable rke2-agent.service
```

### Create K8s Node

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.21

```bash
sudo mkdir -p /etc/rancher/rke2/

sudo tee /etc/rancher/rke2/registries.yaml <<EOF
mirrors:
  "*":
    endpoint:
      - "https://registry.baynex.kr"
EOF

sudo tee /etc/rancher/rke2/config.yaml <<EOF
server:
token:
tls-san:
  - 192.168.2.20
  - 192.168.2.21
  - 192.168.2.22
  - 192.168.2.23
EOF

sudo systemctl start rke2-server.service
sudo journalctl -u rke2-server -f
# Wait for message below
# "Tunnel authorizer set Kubelet Port 0.0.0.0:10250"

sudo cat /var/lib/rancher/rke2/server/token
# K10257bd790d57355c498b72a4c68c2acb21c2fee67cc0a042224c55148250f7db9::server:7e48b2f64a156ba4e0c2b9a1f8930b91
```

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.22~3

```bash
sudo mkdir -p /etc/rancher/rke2/

sudo tee /etc/rancher/rke2/registries.yaml <<EOF
mirrors:
  "*":
    endpoint:
      - "https://registry.baynex.kr"
EOF

sudo tee /etc/rancher/rke2/config.yaml <<EOF
server: https://192.168.2.21:9345
token: K10257bd790d57355c498b72a4c68c2acb21c2fee67cc0a042224c55148250f7db9::server:7e48b2f64a156ba4e0c2b9a1f8930b91
tls-san:
  - 192.168.2.20
  - 192.168.2.21
  - 192.168.2.22
  - 192.168.2.23
EOF

sudo systemctl start rke2-server.service
sudo journalctl -u rke2-server -f
# Wait for message below
# "Tunnel authorizer set Kubelet Port 0.0.0.0:10250"
```

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.24~5

```bash
sudo mkdir -p /etc/rancher/rke2/

sudo tee /etc/rancher/rke2/registries.yaml <<EOF
mirrors:
  "*":
    endpoint:
      - "https://registry.baynex.kr"
EOF

sudo tee /etc/rancher/rke2/config.yaml <<EOF
server: https://192.168.2.21:9345
token: K10257bd790d57355c498b72a4c68c2acb21c2fee67cc0a042224c55148250f7db9::server:7e48b2f64a156ba4e0c2b9a1f8930b91
EOF

sudo systemctl start rke2-agent.service
sudo journalctl -u rke2-agent -f
# Wait for message below
# "Tunnel authorizer set Kubelet Port 0.0.0.0:10250"
```

### Configuration K8s Node

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/rancher/rke2/rke2.yaml $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
sudo cp /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/
```

## Bootstrap

> ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.19

### Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

```bash
helm version
# version.BuildInfo{Version:"v3.21.0", GitCommit:"e0878d41b711792be60777fd65ad23a101e6b85f", GitTreeState:"clean", GoVersion:"go1.25.10"}
```

### Enable Auto-completion for Kubectl in a Linux Bash Shell

```bash
echo 'source <(kubectl completion bash)' >>~/.bashrc
echo 'alias k=kubectl' >>~/.bashrc
echo 'complete -o default -F __start_kubectl k' >>~/.bashrc
```

## kube-vip

### Installation with Helm

> kube-vip 를 이용하여 RKE2 의 서버 주소(:9345)로 사용하려면 Master Nodes 에만 배포되도록 nodeAffinity 를 설정한다.

```bash
helm repo add kube-vip https://kube-vip.github.io/helm-charts
helm repo update kube-vip
helm search repo kube-vip
```

```bash
helm upgrade kube-vip kube-vip/kube-vip \
  --version 0.9.9 \
  --install \
  --namespace kube-vip \
  --create-namespace \
  --set config.address="192.168.2.20" \
  --set-string env.vip_interface="eth0" \
  --set-string env.vip_arp="true" \
  --set-string env.lb_enable="false" \
  --set-string env.vip_subnet="24" \
  --set-string env.cp_enable="true" \
  --set-string env.svc_enable="false" \
  --set-string env.vip_leaderelection="true" \
  --set affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms[0].matchExpressions[0].key="node-role\.kubernetes\.io/master" \
  --set affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms[0].matchExpressions[0].operator="Exists" \
  --set affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms[1].matchExpressions[0].key="node-role\.kubernetes\.io/control-plane" \
  --set affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms[1].matchExpressions[0].operator="Exists"
```

```bash
watch kubectl get all -n kube-vip

helm get values kube-vip -n kube-vip
```

## Kubernetes API Server 주소 vip 로 변경

```bash
# For All Nodes
sudo sed -i '/^server/ c\server: https://192.168.2.20:9345' /etc/rancher/rke2/config.yaml
sudo sed -i '/^token/ c\token: K10257bd790d57355c498b72a4c68c2acb21c2fee67cc0a042224c55148250f7db9::server:7e48b2f64a156ba4e0c2b9a1f8930b91' /etc/rancher/rke2/config.yaml
```

```bash
# For Only Master Nodes
sudo systemctl restart rke2-server.service
sudo journalctl -u rke2-server -f
```

```bash
# For Only Worker Nodes
sudo systemctl restart rke2-agent.service
sudo journalctl -u rke2-agent -f
```

## MetalLB

- https://metallb.universe.tf/installation/

### Installation with Helm

```bash
helm repo add metallb https://metallb.github.io/metallb
helm repo update metallb
helm search repo metallb
```

```bash
helm upgrade metallb metallb/metallb \
  --version 0.16.1 \
  --install \
  --namespace metallb-system \
  --create-namespace

watch kubectl get all -n metallb-system
```

```bash
cat << EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: ippool
  namespace: metallb-system
spec:
  addresses:
  - "192.168.2.28-192.168.2.50"
  autoAssign: true
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
spec:
  ipAddressPools:
  - ippool
  interfaces:
  - eth0
EOF
```

## Cert Manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update jetstack
helm search repo jetstack
```

```bash
helm upgrade cert-manager jetstack/cert-manager \
  --install \
  --namespace cert-manager \
  --create-namespace \
  --version v1.20.2 \
  --set crds.enabled=true \
  --set config.enableGatewayAPI=true \
  --set 'extraArgs={--dns01-recursive-nameservers-only,--dns01-recursive-nameservers=8.8.8.8:53\,1.1.1.1:53}'
```

```bash
watch kubectl get all -n cert-manager

helm get values cert-manager -n cert-manager
```

### Let's Encrypt

#### dns01

```yaml
cat <<EOF | kubectl apply -f -
---
apiVersion: v1
kind: Secret
metadata:
  name: cloudflare-api-token-secret
  namespace: cert-manager
type: Opaque
stringData:
  api-token: <API Tokens>
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - dns01:
        cloudflare:
          email: khkim@baynex.co.kr
          apiTokenSecretRef:
            name: cloudflare-api-token-secret
            key: api-token
EOF
```

## NGINX Gateway Fabric

- https://github.com/nginx/nginx-gateway-fabric/blob/main/charts/nginx-gateway-fabric/README.md
- https://gateway-api.sigs.k8s.io/guides/getting-started/

```bash
kubectl kustomize \
"https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/experimental?ref=v2.6.3" \
| kubectl apply --server-side -f -
```

```bash
helm upgrade ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --install \
  --namespace nginx-gateway \
  --create-namespace \
  --version 2.6.3 \
  --set nginxGateway.gwAPIExperimentalFeatures.enable=true
```

```bash
watch kubectl get all -n nginx-gateway

helm get values ngf -n nginx-gateway
```

### Gateway - Cross-Namespace routing

```bash
cat << EOF | kubectl -n nginx-gateway apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx-gateway
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: All
    - name: https
      port: 443
      protocol: HTTPS
      hostname: "*.mlops.baynex.kr"
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
        - kind: Secret
          name: mlops.baynex.kr-tls
EOF

watch kubectl get secret,all -n nginx-gateway
```

## Rancher

```bash
helm repo add rancher-prime https://charts.rancher.com/server-charts/prime
helm repo update rancher-prime
helm search repo rancher-prime
```

```bash
helm upgrade rancher rancher-prime/rancher \
  --install \
  --namespace cattle-system \
  --create-namespace \
  --version 2.14.2 \
  --set hostname=rancher.mlops.baynex.kr \
  --set service.type=NodePort \
  --set replicas=3 \
  --set bootstrapPassword=admin01 \
  --set ingress.enabled=false
```

```bash
cat << EOF | kubectl -n cattle-system apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: rancher-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: https
    namespace: nginx-gateway
  hostnames:
  - "rancher.mlops.baynex.kr"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: rancher
      port: 80
EOF
```

```bash
watch kubectl get all -n cattle-system

helm get values rancher -n cattle-system
```

- https://rancher.mlops.baynex.kr
- id : admin
- pw : admin01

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

---

[목차로 돌아가기](./training-day1.md)
