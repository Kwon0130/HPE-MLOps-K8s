# GitLab
## Repository 생성

### Nginx Repository & Nginx Helm Chart Repository 생성

![gitlab](images/gitlab-1.png)

#### Nginx Repository 생성
- GitLab 접속 > Projects > New project
#### Create blank project
- Project name : {hostname}-nginx-repo

- Project URL : URL / Users

- Visibility Level  : Public

- Create project

#### Helm Chart Repository 생성
- Project name : {hostname}-Helm-repo



## Repository main Branch Protect 제거
![gitlab](images/gitlab-2.png)

- top left menu > Settings > Pepository settings > Protected branches > main Unprotect

- Nginx & Helm Chart Repository 적용


## Repository Token 생성
![gitlab](images/gitlab-3.png)

- top left menu > Access tokens > Add new token

- Token name : nginx-token

- Expiration date : X

- Select a role : Owner

- Select scopes : api, read_api, read_repository, write_repository, read_registry, write_registry 

- Create

- Token Value 저장

- Nginx & Helm Chart Repository Token 생성


## Nginx Repository CI/CD Variables 생성
### 4번 이미지

- Project > Settings > CI/CD >Variables

- Minimum role to use pipeline variables : Owner

- Add variable

- Visibility : Visible (PW 및 TOKEN은 Masked)

- Flags : Protect variable 체크 해제

- Key : 표 참고

- Values : 표 참고

#### GitLab CI/CD Variables 설정 목록

| 변수명 (Key) | 입력할 값 (Value) | Masked 여부 | 비고 |
| :--- | :--- | :--- | :--- |
| `ARGOCD_APP_NAME` | `nginx-app` | Visible | ArgoCD 애플리케이션 이름 |
| `ARGOCD_PASSWORD` | `{argocd_PW}` | **Masked** | ArgoCD 관리자 비밀번호 (보호 설정 주의) |
| `ARGOCD_SERVER` | `argocd.{hostname}.{argocd_domain}:80` | Visible | ArgoCD 서버 도메인 및 포트 |
| `ARGOCD_USER` | `{argocd_user}` | Visible | ArgoCD 관리자 계정 ID |
| `CI_IMAGE_NAME` | `{harbor_project_name}/{hostname}-nginx-repo` | Visible | Harbor 컨테이너 이미지 경로 |
| `CI_REGISTRY_URL` | `harbor.baynex.kr` | Visible | Harbor 레지스트리 URL |
| `GIT_USER_EMAIL` | `{hostname}@example.kr` | Visible | Git 커밋용 이메일 주소 |
| `GIT_USER_NAME` | `{hostname}` | Visible | Git 커밋용 사용자 이름 |
| `HARBOR_PASSWORD` | `HPEtrain12345` | **Masked** | Harbor 레지스트리 비밀번호 |
| `HARBOR_USER` | `mlops` | Visible | Harbor 레지스트리 계정 ID |
| `HELM_REPO_TOKEN` | `{helm-repo-token}` | **Masked** | GitLab 헬름 레포지토리 접근용 토큰 |
| `HELM_REPO_URL` | `{gitlab_helm_repo.git}` | Visible | 헬름 차트 Git 레포지토리 URL |


## Repository 원격 주소 연동

디렉토리 생성

```bash
mkdir -p ~/gitlab/{hostname}-nginx-repo
mkdir -p ~/gitlab/{hostname}-helm-repo
```

원격주소 연결
### gitlab-5 이미지

- 원격주소 url은 repository README.md 참고
```bash
cd {repo_directory}
git init --initial-branch=main
git remote add origin https://{user_name}:{repo_token}@gitlab.mlops.baynex.kr/{user_name}/student15-nginx-repo.git
git pull origin main

ls
```

- README.md 파일 확인

- nginx & helm repository 원격주소 연결 진행 



## Git email, username 전역 설정
```bash
sudo apt update
sudo apt install -y git
```
```bash
git config --global user.email "{hostname}@example.com"
git config --global user.name "{hostname}"
```


## Nginx Repository 폴더 구조 생성
- cd {hostname}-nginx-repo

```bash
cat << 'EOF' > index.html
<!DOCTYPE html>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>GitLab 파이프라인 구성 완료 </title>
</head>
<body>
    <div class="success-box">
        <h1>  GitLab 파이프라인 구성 완료 </h1>
    </div>
</body>
</html>
EOF
```
```bash
cat << 'EOF' > Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EOF
```

- gitlab-ci.yaml 에서 tag update stage에서 {cd helm-repo} 수정
  
```bash
cat << 'EOF' > .gitlab-ci.yml
stages:
  - build-image
  - update-tag
  - sync-app

workflow:
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      changes:
        - index.html
      when: always
    - when: never

nginx-image-build:
  stage: build-image
  image: docker:24.0.5                 
  services:
    - docker:24.0.5-dind                
  variables:
    REGISTRY_URL: "$CI_REGISTRY_URL"
    IMAGE_NAME: "$CI_IMAGE_NAME"
    DOCKER_TLS_CERTDIR: "/certs"        
  before_script:
    - echo "$HARBOR_PASSWORD" | docker login "$REGISTRY_URL" -u "$HARBOR_USER" --password-stdin
  script:
    - docker build -t "$REGISTRY_URL/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA" .
    - docker tag "$REGISTRY_URL/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA" "$REGISTRY_URL/$IMAGE_NAME:latest"
    - docker push "$REGISTRY_URL/$IMAGE_NAME:$CI_COMMIT_SHORT_SHA"
    - docker push "$REGISTRY_URL/$IMAGE_NAME:latest"

helm-tag-update:
  stage: update-tag
  image: alpine:latest
  before_script:
    - apk add --no-cache git yq
    - git config --global user.email "$GIT_USER_EMAIL"
    - git config --global user.name "$GIT_USER_NAME"
  script:
    - git clone https://project_token:$HELM_REPO_TOKEN@$HELM_REPO_URL
    - cd {helm-repo}
    - yq eval ".image.tag = \"$CI_COMMIT_SHORT_SHA\"" -i web/values.yaml
    - git add web/values.yaml
    - git commit -m "$CI_COMMIT_SHORT_SHA auto update"
    - git push origin main

argocd-pipeline-sync:
  stage: sync-app
  image: alpine:latest
  script:
    - apk add --no-cache curl
    - curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
    - chmod +x /usr/local/bin/argocd
    - argocd login "$ARGOCD_SERVER" --username "$ARGOCD_USER" --password "$ARGOCD_PASSWORD" --plaintext --grpc-web --insecure
    - argocd app sync "$ARGOCD_APP_NAME" --server "$ARGOCD_SERVER" --plaintext --grpc-web
    - argocd app wait "$ARGOCD_APP_NAME" --server "$ARGOCD_SERVER" --plaintext --grpc-web
EOF
```


### git push
```bash
git add .
git commit -m "nginx-repo-commit"
git push origin main
```

## Helm Chart Repository 폴더 구조 생성
- cd {hostname}-helm-repo

```bash
mkdir web
cd web
mkdir templates
```

```bash
cat << 'EOF' > Chart.yaml
apiVersion: v2
name: nginx
description:  Nginx helm chart
type: application
version: 1.0.0
appVersion: "1.0.0"
EOF
```

```bash
cat << 'EOF' > values.yaml
replicaCount: 1
image:
  repository: harbor.baynex.kr/{project_name}/{hostname-nginx-repo}
  pullPolicy: IfNotPresent
  tag: "afba337a"
service:
  type: ClusterIP
  port: 80
EOF
```

```bash
cd templates
```

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: nginx 
  template:
    metadata:
      labels:
        app: nginx  
    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: "{{ .Values.image.pullPolicy }}"
          ports:
            - containerPort: 80
```
```bash
apiVersion: v1
kind: Service
metadata:
  name: lih-nginx-web
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.port }}
  selector:
    app: lih-nginx-web
```

```bash
git add .
git commit -m "헬름 차트 기본 구조 및 templates 생성 완료"
git push origin main
```


