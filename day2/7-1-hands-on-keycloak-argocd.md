# Keycloak
## 설치

### Postgresql Operator
- Postgresql operator 설치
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

### Keycloak
```sh
kubectl create namespace keycloak
```

keycloak용 postgresql 생성
```sh
cat <<EOF | kubectl apply -f -
apiVersion: "acid.zalan.do/v1"
kind: postgresql
metadata:
  name: keycloak-db-postgresql
  namespace: keycloak
spec:
  teamId: "keycloak"
  volume:
    size: 20Gi
  numberOfInstances: 1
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
```

keycloak 설치
```sh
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
    namespace: nginx-gateway
    sectionName: http
  hostnames:
  - "keycloak.{hostname}.mlops.baynex.kr"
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
```

# ArgoCD
## 설치
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
helm search repo argo
```

```sh
helm upgrade argocd argo/argo-cd \
  --version 9.5.21 \
  --install \
  --namespace argocd \
  --create-namespace \
  --set global.domain="argocd.{hostname}.mlops.baynex.kr" \
  --set configs.params."server\.insecure"=true \
  --set server.httproute.enabled=true \
  --set server.httproute.parentRefs[0].name="nginx-gateway" \
  --set server.httproute.parentRefs[0].namespace="nginx-gateway" \
  --set server.httproute.parentRefs[0].sectionName="http" \
  --set server.httproute.hostnames[0]="argocd.{hostname}.mlops.baynex.kr"
```

```bash
cat << EOF | kubectl -n argocd apply -f -
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: argocd-httproute
spec:
  parentRefs:
  - name: nginx-gateway
    sectionName: http
    namespace: nginx-gateway
  hostnames:
  - "argocd.{hostname}.mlops.baynex.kr"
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

비밀번호 확인

```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

```bash
watch kubectl get all -n argocd

helm get values argocd -n argocd
```

# Keycloak-Argocd 연동 및 RBAC

## 연동
### Realm 
![Keycloak realm creation](./images/7-1-01-keycloak-create-realm.png)
- Manager realms
- Create realm
- name: mlops 생성

### Client
Client -> Create Client

![Keycloak client creation](./images/7-1-02-keycloak-create-client.png)
- Client ID: argocd
- Next

![Keycloak client authentication](./images/7-1-03-keycloak-client-authentication.png)
- Client authentication **On**
- Next

![Keycloak valid redirect URI](./images/7-1-04-keycloak-valid-redirect-uri.png)
- Validation: `http://argocd.{hostname}.mlops.baynex.kr/auth/callback`
- Save
## RBAC

### Keycloak 설정

#### Group
- Groups -> Create Group
![Keycloak group creation](./images/7-1-05-keycloak-create-groups.png)
- argocd-web
- argocd-was
- argocd-db

#### User
- Users -> Create new user
![Keycloak user creation](./images/7-1-06-keycloak-create-user.png)
- Email verified **On**
- Groups -> Join Groups 클릭하여 생성한 그룹에 맞게 join
	- `argocd-web:user-web`
	- `argocd-was:user-was`
	- `argocd-db:user-db`

- 각 User 생성이 되고나서 Credentials (password) 설정
![Keycloak user credentials](./images/7-1-07-keycloak-user-credentials.png)
![Keycloak password setup](./images/7-1-08-keycloak-set-password.png)
- Password: `hpetrain`
- Test 환경에서는 `Temporary` **Off** 권장

#### Groups Mapper
groups 생성
![Keycloak client scope creation](./images/7-1-09-keycloak-create-client-scope.png)
- Client Scope -> Create client scope

![Keycloak add client scope](./images/7-1-10-keycloak-add-client-scope.png)
- Client -> argocd -> Client Scope -> Add client scope 선택
![Keycloak default client scope](./images/7-1-11-keycloak-default-client-scope.png)
- groups 체크 -> Default  선택 


![Keycloak group membership mapper](./images/7-1-12-keycloak-group-membership-mapper.png)
- Client Scopes -> Groups -> Mappers -> Configure a new mapper 선택 후 Group membership 선택

![Keycloak groups mapper settings](./images/7-1-13-keycloak-groups-mapper-settings.png)
- name: groups
- token claim name: groups
- Full group path - off
- Add to ID token - on
- Add to access token - on
- Add to userinfo - on

### Argocd 설정
- Keycloak과 Argocd 연동을 위해 Client Secret 값이 필요
![Keycloak client credentials](./images/7-1-14-keycloak-client-credentials.png)
- Clients -> argocd 선택

![Keycloak client secret](./images/7-1-15-keycloak-client-secret.png)
Credentials -> `Client Secret` Copy

---
#### Argocd oidc config 설정
```sh
vim argocd-rbac-values.yaml
```

```yaml
configs:
  cm:
    url: "http://argocd.{hostname}.mlops.baynex.kr"
    oidc.config: |
      name: Keycloak
      issuer: http://keycloak.{hostname}.mlops.baynex.kr/realms/mlops
      clientID: argocd
      clientSecret: {Keycloak Client Secret Paste}
      requestedScopes: ["openid", "profile", "email", "groups"]

  rbac:
    scopes: "[groups]"
    policy.default: ""
    policy.csv: |
      ###########################################################
      # 1) 프로젝트별 READ-ONLY 역할
      ###########################################################
      p, role:web-ro, applications, get, web/*, allow
      p, role:web-ro, projects, get, web, allow

      p, role:was-ro, applications, get, was/*, allow
      p, role:was-ro, projects, get, was, allow

      p, role:db-ro, applications, get, db/*, allow
      p, role:db-ro, projects, get, db, allow

      ###########################################################
      # 2) 프로젝트별 READ-WRITE 역할
      ###########################################################
      p, role:web-rw, applications, get, web/*, allow
      p, role:web-rw, applications, create, web/*, allow
      p, role:web-rw, applications, update, web/*, allow
      p, role:web-rw, applications, delete, web/*, allow
      p, role:web-rw, applications, sync, web/*, allow
      p, role:web-rw, applications, override, web/*, allow
      p, role:web-rw, applications, action/*, web/*, allow
      p, role:web-rw, projects, get, web, allow

      p, role:was-rw, applications, get, was/*, allow
      p, role:was-rw, applications, create, was/*, allow
      p, role:was-rw, applications, update, was/*, allow
      p, role:was-rw, applications, delete, was/*, allow
      p, role:was-rw, applications, sync, was/*, allow
      p, role:was-rw, applications, override, was/*, allow
      p, role:was-rw, applications, action/*, was/*, allow
      p, role:was-rw, projects, get, was, allow

      p, role:db-rw, applications, get, db/*, allow
      p, role:db-rw, applications, create, db/*, allow
      p, role:db-rw, applications, update, db/*, allow
      p, role:db-rw, applications, delete, db/*, allow
      p, role:db-rw, applications, sync, db/*, allow
      p, role:db-rw, applications, override, db/*, allow
      p, role:db-rw, applications, action/*, db/*, allow
      p, role:db-rw, projects, get, db, allow

      ###########################################################
      # 3) Keycloak 그룹 → Argo CD 역할 바인딩
      ###########################################################
      g, argocd-web, role:web-rw
      g, argocd-web, role:was-ro

      g, argocd-was, role:web-rw
      g, argocd-was, role:was-rw
      g, argocd-was, role:db-ro

      g, argocd-db, role:db-rw
```

```sh
helm upgrade argocd argo/argo-cd \
  --version 9.5.21 \
  --install \
  --namespace argocd \
  --create-namespace \
  --set global.domain="argocd.{hostname}.mlops.baynex.kr" \
  --set configs.params."server\.insecure"=true \
  --set server.httproute.enabled=true \
  --set server.httproute.parentRefs[0].name="nginx-gateway" \
  --set server.httproute.parentRefs[0].namespace="nginx-gateway" \
  --set server.httproute.parentRefs[0].sectionName="http" \
  --set server.httproute.hostnames[0]="argocd.{hostname}.mlops.baynex.kr" \
  -f argocd-rbac-values.yaml
```

argocd 접속
- 각자 배포한 argocd url로 접속
- `LOG IN VIA KEYCLOAK` 선택
- admin 계정 접속
	- admin / admin

## Test
### ArgoCD Projects 생성
```sh
vim argocd-rbac-projects.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: web
  namespace: argocd
spec:
  description: Web project

  sourceRepos:
    - '*'

  destinations:
    - namespace: '*'
      server: https://kubernetes.default.svc

  clusterResourceWhitelist:
    - group: '*'
      kind: '*'

  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
---
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: was
  namespace: argocd
spec:
  description: WAS project

  sourceRepos:
    - '*'

  destinations:
    - namespace: '*'
      server: https://kubernetes.default.svc

  clusterResourceWhitelist:
    - group: '*'
      kind: '*'

  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
---
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: db
  namespace: argocd
spec:
  description: DB project

  sourceRepos:
    - '*'

  destinations:
    - namespace: '*'
      server: https://kubernetes.default.svc

  clusterResourceWhitelist:
    - group: '*'
      kind: '*'

  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
```

```sh
kubectl apply -f argocd-rbac-projects.yaml
```

### ArgoCD Repositories 생성
- Settings -> Repositories -> Connect repo
![ArgoCD repository connection](./images/7-1-16-argocd-connect-repository.png)
- VIA HTTP/HTTPS 선택
- Projects 선택
- `https://gitlab.mlops.baynex.kr/hjkim/mlops-train.git` 입력 후 Connect

### ArgoCD Application 생성
- Applications -> NEW APP
![ArgoCD new application](./images/7-1-17-argocd-new-application.png)
- Application Name
	- web-nginx / was-nginx / db-nginx
- Project Name
	- web / was / db
- AUTO-CREATE NAMESPACE 체크

![ArgoCD application source](./images/7-1-18-argocd-application-source.png)
- Source
	- Repository URL - `https://gitlab.mlops.baynex.kr/hjkim/mlops-train.git`
	- Path - `day2/nginx`
![ArgoCD application destination](./images/7-1-19-argocd-application-destination.png)
- Destination
	- Cluster URL - `https://kubernetes.default.svc`
	- Namespace - web-nginx / was-nginx / db-nginx

- Create
- 이후 Sync 실행
	- 이 과정을 web, was, db에 대해 모두 진행
### RBAC 확인
- 시크릿 브라우저로 테스트 권장
- LOG IN VIA KEYCLOAK 선택
- 이전에 생성한 User로 테스트 진행
	- user-web / user-was / user-db
	- 최초 로그인시 email, first name, last name 입력 페이지는 아무 test값 입력
- User 변경하면서 테스트 진행
