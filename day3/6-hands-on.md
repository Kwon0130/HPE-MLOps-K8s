목표
```
code-repo
  └─ GitLab CI
       ├─ docker build
       ├─ Harbor push: latest, short sha
       └─ argocd app create/set/sync
                 ↓
chart-repo
  └─ nginx Helm chart
                 ↓
ArgoCD → Kubernetes nginx 배포
```

# GitLab
- [Gitlab 접속](https://gitlab.mlops.baynex.kr)
- Google 계정 로그인

## Projects 생성
![GitLab new project](./images/6-01-gitlab-new-project.png)
- Projects -> New Project

![GitLab create blank project](./images/6-02-gitlab-create-blank-project.png)
- Create blank project

![GitLab project settings](./images/6-03-gitlab-project-settings.png)
- Project name - Project 이름 설정
	- 아래 이름으로 Project 두개 생성
		- student-xx-code-repo
		- student-xx-chart-repo
- Project URL - User 선택
- Visibility Level - **Public** 설정

## Git CLI 설치 및 인증 준비

### Git CLI 설치

Windows는 Git for Windows를 설치한다.

- https://git-scm.com/download/win

macOS는 Homebrew로 설치한다.

```sh
brew install git
```

Ubuntu는 apt로 설치한다.

```sh
sudo apt update
sudo apt install -y git
```

설치 확인:

```sh
git --version
```

### Git 기본 설정

```sh
git config --global user.name "<git user name>"
git config --global user.email "<본인 GitLab 이메일>"
```

### GitLab 인증

이번 실습은 `HTTPS + Personal Access Token` 방식을 사용

GitLab에서 Token 생성:

- 사용자 아이콘 -> Preferences
- Access -> `Personal access tokens`
- Add new token
- Scopes: `read_repository`, `write_repository`
- 생성된 token 복사 후 별도 메모에 저장
	- 처음 생성시에만 복사 가능. 분실시 재발급 필요

`git clone`, `git push`에서 인증을 물어보면 아래처럼 입력한다.

```text
Username: GitLab 사용자명
Password: GitLab 비밀번호가 아니라 생성한 Token
```

비밀번호 방식은 SSO/2FA 환경에서 실패할 수 있으므로 사용하지 않는다.
SSH key 방식은 가능하지만 이번 실습에서는 선택 사항으로만 사용한다.

## Project Clone
GitLab Project 주소 복사
![GitLab clone HTTPS URL](./images/6-04-gitlab-clone-https-url.png)
- 생성한 프로젝트 페이지에서 `Code` -> `Clone with HTTPS` 주소 복사

### VSCode를 사용한 Clone
VScode를 통해서 Project Clone
![VSCode clone repository](./images/6-05-vscode-clone-repository.png)
- 1번 아이콘 클릭 -> `Clone Repository` 클릭 -> 3번 필드에 복사한 gitlab project 주소를 붙여넣고 실행

### CLI를 사용한 Clone

```sh
git clone <복사한 Gitlab project 주소 붙여넣기>
```

code, chart repo 모두 clone 진행
# Chart Repository

## Sample Chart 작성

```sh
cd ~/student-xx-chart-repo
mkdir -p nginx/templates
touch nginx/Chart.yaml nginx/values.yaml nginx/templates/deployment.yaml nginx/templates/service.yaml nginx/templates/httproute.yaml nginx/templates/_helpers.tpl
```

생성된 디렉토리 구조 확인
```sh
cd nginx
```

```
.
├── Chart.yaml
├── templates
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── httproute.yaml
│   └── service.yaml
└── values.yaml
```

Chart.yaml
```yaml
apiVersion: v2
name: nginx
description: A simple nginx Helm chart
type: application
version: 0.1.0
appVersion: "1.27"
```

values.yaml
- xx 부분 변경
```yaml
replicaCount: 1

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

httproute:
  enabled: true
  gatewayName: nginx-gateway
  gatewayNamespace: nginx-gateway
  sectionName: http
  hostname: nginx.student-xx.mlops.baynex.kr

resources: {}
```

`templates/_helpers.tpl`

```
{{- define "nginx.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "nginx.fullname" -}}
{{- if .Values.fullnameOverride -}}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- $name := default .Chart.Name .Values.nameOverride -}}
{{- if contains $name .Release.Name -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}
{{- end -}}

{{- define "nginx.labels" -}}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/name: {{ include "nginx.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}

{{- define "nginx.selectorLabels" -}}
app.kubernetes.io/name: {{ include "nginx.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}
```

templates/deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "nginx.fullname" . }}
  labels:
    {{- include "nginx.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "nginx.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "nginx.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

templates/service.yaml
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "nginx.fullname" . }}
  labels:
    {{- include "nginx.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
      name: http
  selector:
    {{- include "nginx.selectorLabels" . | nindent 4 }}
```

templates/httproute.yaml
```yaml
{{- if .Values.httproute.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: {{ include "nginx.fullname" . }}
  labels:
    {{- include "nginx.labels" . | nindent 4 }}
spec:
  parentRefs:
    - name: {{ .Values.httproute.gatewayName }}
      namespace: {{ .Values.httproute.gatewayNamespace }}
      sectionName: {{ .Values.httproute.sectionName }}
  hostnames:
    - {{ .Values.httproute.hostname | quote }}
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: {{ include "nginx.fullname" . }}
          port: {{ .Values.service.port }}
{{- end }}
```

## Chart Repository Push

앞에서 작성한 nginx chart를 GitLab에 push한다.

```sh
cd student-xx-chart-repo

git add nginx
git commit -m "add nginx helm chart"
git branch -M main
git push origin main
```

GitLab 화면에서 확인한다.

- `student-xx-chart-repo` 접속
- `Code` 메뉴 클릭
- `nginx/Chart.yaml`, `nginx/values.yaml`, `nginx/templates/` 파일들이 올라갔는지 확인
# Code Repository

## Workflow
### 선행 조건

Variables 등록
- GitLab -> student-xx-code-repo 선택 -> Settings -> CI/CD -> Variables -> Add variable
- 아래 값들 등록

|       Key       |     Value      | Masked | Visible |
| :-------------: | :------------: | :----: | :-----: |
| ARGOCD_USERNAME |     admin      |   N    |    Y    |
| ARGOCD_PASSWORD | 아래 명령어 실행 후 기입 |   Y    |    N    |
|   HARBOR_USER   |     mlops      |   N    |    Y    |
| HARBOR_PASSWORD | HPEtrain12345  |   Y    |    N    |

argocd password 확인
```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

![GitLab CI/CD variables](./images/6-06-gitlab-cicd-variables.png)

이번 실습에서는 CI가 chart repo에 commit하지 않는다.
따라서 PAT는 사용하지 않고, GitLab CI에서 ArgoCD CLI로 직접 `image.tag` 값을 바꾼 뒤 sync한다.

---

## Code Repository 파일 생성

`student-xx-code-repo` 폴더를 열고 아래 파일 3개를 생성한다.

```text
student-xx-code-repo/
├── .gitlab-ci.yml
├── Dockerfile
└── index.html
```

### index.html

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>GitLab CI/CD Hands-on</title>
  </head>
  <body>
    <h1>GitLab CI/CD Hands-on</h1>
    <p>nginx deployed by GitLab CI and ArgoCD</p>
  </body>
</html>
```

### Dockerfile

```dockerfile
FROM nginx:1.27-alpine

COPY index.html /usr/share/nginx/html/index.html
```

### .gitlab-ci.yml

- 아래 값에서 `student-xx` 부분은 본인 정보에 맞게 수정한다.
- `CHART_REPO_URL` 분은 아래 값을 복사해서 붙여넣는다.

**주의)** 파일 확장자를 `yaml`로 입력하면 pipeline이 동작하지 않으니 `yml`로 작성

![GitLab CI YAML file](./images/6-07-gitlab-ci-yml-file.png)

```yaml
stages:
  - build-image
  - deploy

variables:
  HARBOR_REGISTRY: harbor.baynex.kr
  HARBOR_PROJECT: mlops
  IMAGE_NAME: student-xx-nginx
  IMAGE_REPOSITORY: "$HARBOR_REGISTRY/$HARBOR_PROJECT/$IMAGE_NAME"

  ARGOCD_SERVER: argocd.student-xx.mlops.baynex.kr
  APP_NAME: student-xx-nginx
  DEST_NAMESPACE: student-xx
  NGINX_HOSTNAME: nginx.student-xx.mlops.baynex.kr

  CHART_REPO_URL: https://gitlab.mlops.baynex.kr/<gitlab-user>/student-xx-chart-repo.git
  CHART_PATH: nginx

build-image:
  stage: build-image
  image: docker:24.0.5
  services:
    - docker:24.0.5-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$HARBOR_PASSWORD" | docker login "$HARBOR_REGISTRY" -u "$HARBOR_USER" --password-stdin
  script:
    - docker build -t "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" .
    - docker tag "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" "$IMAGE_REPOSITORY:latest"
    - docker push "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA"
    - docker push "$IMAGE_REPOSITORY:latest"
  only:
    - main

deploy-nginx:
  stage: deploy
  image:
    name: quay.io/argoproj/argocd:v2.13.3
    entrypoint: [""]
  needs:
    - build-image
  before_script:
    - argocd login "$ARGOCD_SERVER" --username "$ARGOCD_USERNAME" --password "$ARGOCD_PASSWORD" --grpc-web --insecure
  script:
    - |
      if argocd app get "$APP_NAME" --grpc-web > /dev/null 2>&1; then
        argocd app set "$APP_NAME" \
          --helm-set image.repository="$IMAGE_REPOSITORY" \
          --helm-set image.tag="$CI_COMMIT_SHORT_SHA" \
          --helm-set httproute.hostname="$NGINX_HOSTNAME" \
          --grpc-web
      else
        argocd app create "$APP_NAME" \
          --repo "$CHART_REPO_URL" \
          --path "$CHART_PATH" \
          --dest-server https://kubernetes.default.svc \
          --dest-namespace "$DEST_NAMESPACE" \
          --sync-option CreateNamespace=true \
          --helm-set image.repository="$IMAGE_REPOSITORY" \
          --helm-set image.tag="$CI_COMMIT_SHORT_SHA" \
          --helm-set httproute.hostname="$NGINX_HOSTNAME" \
          --grpc-web
      fi
    - argocd app sync "$APP_NAME" --grpc-web
    - argocd app wait "$APP_NAME" --health --timeout 300 --grpc-web
  only:
    - main
```

---

## Pipeline 실행

code repo를 GitLab에 push한다.

```sh
cd student-xx-code-repo

git add .
git commit -m "add nginx cicd pipeline"
git branch -M main
git push origin main
```

GitLab 화면에서 pipeline을 확인한다.

- `student-xx-code-repo` 접속
- 왼쪽 메뉴 `Build` -> `Pipelines` 클릭
- 방금 실행된 pipeline 클릭
- `build-image`, `deploy-nginx` job이 모두 초록색으로 성공하는지 확인

---

## Harbor 확인

Harbor에서 image tag가 생성됐는지 확인한다.

- [Harbor 접속](https://harbor.baynex.kr)
- `Projects` 클릭
- `mlops` project 클릭
- `student-xx-nginx` repository 클릭
- 아래 두 tag가 있는지 확인

```text
latest
<git commit short hash>
```

예시:

```text
latest
a1b2c3d4
```

---

## ArgoCD 확인

ArgoCD에서 nginx Application이 생성됐는지 확인한다.

- [ArgoCD 접속](https://argocd.student-xx.mlops.baynex.kr)
- 로그인
- `student-xx-nginx` Application 클릭
- 상태 확인

```text
SYNC STATUS: Synced
HEALTH STATUS: Healthy
```

Application 상세 화면에서 Deployment를 클릭하면 실제 nginx Pod 상태를 확인할 수 있다.

Nginx 웹 접속 확인

```sh
kubectl -n student-xx get httproute
```

- `http://nginx.student-xx.mlops.baynex.kr`

---

## 변경 배포 테스트

`index.html` 내용을 조금 수정한다.

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>GitLab CI/CD Hands-on</title>
  </head>
  <body>
    <h1>GitLab CI/CD Hands-on v2</h1>
    <p>updated by a new Git commit</p>
  </body>
</html>
```

다시 push한다.

```sh
git add index.html
git commit -m "update nginx page"
git push origin main
```

다시 확인한다.

- GitLab `Build` -> `Pipelines`에서 새 pipeline 성공 확인
- Harbor에서 새로운 `<git commit short hash>` tag가 추가됐는지 확인
- Harbor의 `latest` tag가 새 이미지로 변경됐는지 확인
- ArgoCD에서 `student-xx-nginx` Application이 다시 sync됐는지 확인
- 배포한 Httproute 주소로 Nginx 페이지가 정상적으로 로딩 되는지 확인

---

## 실습 결과

```text
1. code-repo에 코드 push
2. GitLab Runner가 Docker image build
3. Harbor에 latest, git commit short hash tag로 push
4. GitLab CI가 ArgoCD CLI 실행
5. ArgoCD Application 생성 또는 image tag 변경
6. ArgoCD sync
7. Kubernetes에 nginx 배포
8. Nginx page 확인
```
