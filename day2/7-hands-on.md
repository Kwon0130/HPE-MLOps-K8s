# 2일차 실습

## KeyCloak 설치
namespace 생성

```bash
kubectl create namespace my-keycloak-operator
```

Kecloak 관련 CRD 설치
```bash
kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.1.0/kubernetes/keycloaks.k8s.keycloak.org-v1.yml

kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.1.0/kubernetes/keycloakrealmimports.k8s.keycloak.org-v1.yml

kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/26.1.0/kubernetes/kubernetes.yml --namespace my-keycloak-operator
```

PostgreSQL & PVC 생성
```bash
cat <<'EOF' > keycloak-db.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: my-keycloak-operator
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: nfs-csi # 사전에 생성하신 StorageClass 이름 지정
  resources:
    requests:
      storage: 10Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: my-keycloak-operator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16.1
        env:
        - name: POSTGRES_DB
          value: keycloak
        - name: POSTGRES_USER
          value: keycloak_admin
        - name: POSTGRES_PASSWORD
          value: "P@ssw0rd" 
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: pgdata
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: pgdata
        persistentVolumeClaim:
          claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-db
  namespace: my-keycloak-operator
spec:
  selector:
    app: postgres
  ports:
  - protocol: TCP
    port: 5432
    targetPort: 5432
EOF
```
```bash
kubectl apply -f keycloak-db.yaml
```


PVC가 Bound 되었고 PostgreSQL 포드가 Running 인지 확인

```bash
kubectl get pvc,pod -n my-keycloak-operator
```

Keycloak Secret 생성
```bash
kubectl create secret generic keycloak-admin-creds \
  --namespace my-keycloak-operator \
  --from-literal=username=admin \
  --from-literal=password="P@ssw0rd"
```


DB Secret 생성
```bash
kubectl create secret generic keycloak-db-secret \
  --from-literal=username=testuser \
  --from-literal=password=testpassword \
  -n my-keycloak-operator
```

KeyClaok 배포
```bash
cat <<'EOF' > keycloak-instance.yaml
apiVersion: k8s.keycloak.org/v2beta1
kind: Keycloak
metadata:
  name: my-keycloak
  namespace: my-keycloak-operator
spec:
  instances: 1 
  image: quay.io/keycloak/keycloak:26.1.0 
  secret: keycloak-admin-creds # 
  db:
    vendor: postgres
    host: postgres-db 
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  http:
    httpEnabled: true
  hostname:
    hostname: keycloak.192.168.1.65.sslip.io
    strict: false
  proxy:
    headers: xforwarded 
  ingress:
    enabled: false
EOF
```
```bash
kubectl apply -f keycloak-instance.yaml
```


KeyCloak 확인
```bash
kubectl get pod -n my-keycloak-operator
```

HTTPRoute 생성
```bash
cat <<'EOF' > keycloak-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: keycloak-route
  namespace: my-keycloak-operator
spec:
  parentRefs:
  - name: gateway 
    namespace: nginx-gateway
  hostnames:
  - "keycloak.192.168.1.65.sslip.io"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: my-keycloak-service 
      port: 8080
EOF
```
```bash
kubectl apply -f keycloak-route.yaml
```


## ArgoCD 설치
namespace 생성
```bash
kubectl create namespace argocd
```

helm 등록 및 업데이트
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

values.yaml 생성
```bash
global:
  # 필요 시 전역 도메인 설정
  domain: argocd.lih.local

server:
  extraArgs:
    - --insecure

  env:
    - name: ARGOCD_SERVER_X_FORWARDED_HEADERS
      value: "true" 
```

ArgoCD 설치
```bash
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --values values.yaml
```

HTTPRoute 생성
```bash
cat <<'EOF' > argocd-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: argocd-route
  namespace: argocd
spec:
  parentRefs:
  - name: gateway
    namespace: nginx-gateway
  hostnames:
  - "argocd.192.168.1.65.sslip.io"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: argocd-server
      port: 80
EOF
```

```bash
kubectl apply -f argocd-route.yaml
```

argoCD 초기 PW 조회
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

1. 외부 PC의 hosts 파일에 VM_IP argocd.hpe.local 등록
2. 브라우저에서 http://argocd.hpe.local 접속
3. ID: admin / PW: 위에서 복호화된 텍스트 문장 입력 후 진입



## Keycloak & ArgoCD OIDC 설정

#### Realms 생성 
![Realm](images/1-keycloak.png)
1. KeyCloack 접속 > Managee realms > Create realm
2. Realm name : mlops 입력
3. Enabled : On


#### admin 계정 생성

![admin-user](images/2-key.png)

1. manage realms > master 선택 > Users > Add user 클릭

Username : admin

Create 클릭


![admin-pw](images/3-key.png)

2. Credentials > Set password 클릭
Password : pw 지정

Temporary : Off

Save 클릭



3. admin 계정 Role mapping
![admin-role](images/4-key.png)

Users > admin > Role mapping > Assign role 클릭 > Realm roles 클릭

admin 선택 > Assign 클릭










