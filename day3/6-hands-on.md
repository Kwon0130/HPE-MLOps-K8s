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

- readme 파일 확인

- nginx & helm repository 원격주소 연결진행 






## Repository 폴더 구조 생성






