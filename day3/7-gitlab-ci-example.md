# Ray 이미지 빌드 → Harbor → Helm Chart Repo 태그 갱신 → ArgoCD Sync 파이프라인

> GitLab repository의 Python 코드를 **Ray 기반 이미지로 빌드(docker CLI)** 하여 **Harbor**에 push하고, 별도 **Helm chart repo의 이미지 태그(short hash)** 를 갱신한 뒤 **ArgoCD sync**를 트리거하는 전체 구성을, `Dockerfile`과 `.gitlab-ci.yml` 및 설명으로 통합 정리합니다.

---

## 1. 전체 흐름

```mermaid
flowchart LR
  dev["개발자 push (앱 repo)"] --> build["① Ray 이미지 빌드<br/>(docker build)"]
  build --> push["② Harbor push<br/>(docker push)"]
  push --> bump["③ chart repo 태그 갱신<br/>(yq + git push)"]
  bump --> sync["④ ArgoCD sync 트리거"]
  sync --> k8s["클러스터 배포"]
```

| 단계        | 잡                | 도구                       |
| ----------- | ----------------- | -------------------------- |
| ① 빌드      | `build-and-push`  | **docker CLI (DinD)**      |
| ② push      | `build-and-push`  | docker push → Harbor       |
| ③ 태그 갱신 | `update-manifest` | git + yq → Helm chart repo |
| ④ 배포      | `argocd-sync`     | argocd CLI                 |

---

## 2. 사전 준비 — 필요한 CI/CD 변수

GitLab → Settings → CI/CD → Variables 에 **masked/protected** 로 등록합니다.

| 분류         | 변수                | 예시/설명                                                |
| ------------ | ------------------- | -------------------------------------------------------- |
| Harbor       | `HARBOR_REGISTRY`   | `harbor.example.com`                                     |
|              | `HARBOR_PROJECT`    | `mlops`                                                  |
|              | `HARBOR_USER`       | robot 계정 (예: `robot$mlops+ci`)                        |
|              | `HARBOR_PASSWORD`   | robot 시크릿                                             |
| Chart repo   | `CHART_REPO_HOST`   | `gitlab.example.com`                                     |
|              | `CHART_REPO_PATH`   | `platform/app-manifests`                                 |
|              | `CHART_REPO_BRANCH` | `main`                                                   |
|              | `CHART_VALUES_PATH` | `charts/ray-app/values-dev.yaml`                         |
|              | `CHART_TOKEN_USER`  | Project Access Token 이름 / Deploy Token 사용자          |
|              | `CHART_TOKEN`       | `write_repository` 권한 토큰                             |
| ArgoCD       | `ARGOCD_SERVER`     | `argocd.example.com`                                     |
|              | `ARGOCD_APP`        | `ray-app-dev`                                            |
|              | `ARGOCD_AUTH_TOKEN` | ArgoCD 계정/유저 토큰                                    |
| (선택) Nexus | `NEXUS_PYPI_URL`    | `https://nexus.example.com/repository/pypi-proxy/simple` |

---

## 3. `Dockerfile`

Ray 베이스 이미지에 Python 의존성과 애플리케이션 소스를 얹습니다.

```dockerfile
# Ray 기반 애플리케이션 이미지
# GPU/ML 워크로드는 rayproject/ray-ml 또는 CUDA 베이스 사용 고려
ARG RAY_VERSION=2.40.0
FROM rayproject/ray:${RAY_VERSION}-py311

WORKDIR /app

# (선택) Nexus pip proxy를 통해 의존성 수급
ARG PIP_INDEX_URL=""
COPY requirements.txt .
RUN pip install --no-cache-dir \
    ${PIP_INDEX_URL:+--index-url ${PIP_INDEX_URL}} \
    -r requirements.txt

# 애플리케이션 소스 복사
COPY . .

# 예: Ray Serve 또는 Ray Job 엔트리포인트
# (필요에 맞게 수정: ray start / serve run / python main.py 등)
CMD ["python", "main.py"]
```

**설명**

- `RAY_VERSION` / `PIP_INDEX_URL` 을 **build-arg** 로 받아 파이프라인에서 주입합니다.
- `PIP_INDEX_URL` 이 비어 있으면 일반 PyPI, 값이 있으면 **Nexus proxy** 를 사용합니다(`${VAR:+...}` 패턴).
- 실제 실행 형태(`python main.py` / `serve run` / `ray job submit`)에 맞춰 `CMD` 를 조정하세요.

---

## 4. `.gitlab-ci.yml` (docker CLI 빌드)

```yaml
# =============================================================================
# 흐름: ① Ray 이미지 빌드(docker build) → ② Harbor push(docker push)
#       → ③ Helm chart repo 이미지 태그(short hash) 갱신 → ④ ArgoCD sync
# =============================================================================

stages:
  - build # ① + ② : docker build & push
  - update-manifest # ③ : chart repo 태그 갱신
  - deploy # ④ : ArgoCD sync

variables:
  RAY_VERSION: "2.40.0"
  IMAGE_NAME: "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/ray-app"
  IMAGE_TAG: "${CI_COMMIT_SHORT_SHA}" # short hash 태그
  IMAGE: "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/ray-app:${CI_COMMIT_SHORT_SHA}"

# 앱 소스 repo의 main 브랜치 push에서만 동작
workflow:
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

# -----------------------------------------------------------------------------
# ① + ②  docker CLI로 Ray 이미지 빌드 & Harbor push (Docker-in-Docker)
# -----------------------------------------------------------------------------
build-and-push:
  stage: build
  image: docker:27
  services:
    - docker:27-dind # ⚠️ DinD는 privileged 모드 러너 필요
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    # Harbor 로그인
    - echo "$HARBOR_PASSWORD" | docker login "$HARBOR_REGISTRY" -u "$HARBOR_USER" --password-stdin
    # 빌드 (RAY_VERSION / Nexus pip proxy를 build-arg로 전달)
    - >-
      docker build
      --build-arg RAY_VERSION="$RAY_VERSION"
      --build-arg PIP_INDEX_URL="$NEXUS_PYPI_URL"
      -t "$IMAGE"
      -t "$IMAGE_NAME:latest"
      .
    # push
    - docker push "$IMAGE"
    - docker push "$IMAGE_NAME:latest"

# -----------------------------------------------------------------------------
# ③  별도 Helm chart repo의 이미지 태그(short hash) 갱신
#     → 이 커밋이 GitOps의 "원하는 상태" 변경 = 배포 트리거
# -----------------------------------------------------------------------------
update-manifest:
  stage: update-manifest
  image: alpine:3.20
  needs: ["build-and-push"]
  variables:
    GIT_STRATEGY: none # 앱 소스 체크아웃 불필요(차트 repo만 다룸)
  before_script:
    - apk add --no-cache git yq
  script:
    - git config --global user.email "gitlab-ci@example.com"
    - git config --global user.name  "gitlab-ci"
    # 토큰 인증으로 chart repo 클론
    - git clone "https://${CHART_TOKEN_USER}:${CHART_TOKEN}@${CHART_REPO_HOST}/${CHART_REPO_PATH}.git" chart-repo
    - cd chart-repo
    - git checkout "${CHART_REPO_BRANCH}"
    # values 파일의 image.tag를 short hash로 갱신
    - yq -i ".image.tag = \"${IMAGE_TAG}\"" "${CHART_VALUES_PATH}"
    - git add "${CHART_VALUES_PATH}"
    # 변경이 없으면 커밋 생략. [skip ci]로 chart repo 파이프라인 루프 방지
    - |
      if git diff --cached --quiet; then
        echo "변경 없음 - 커밋 생략"
      else
        git commit -m "deploy(ray-app): ${IMAGE_TAG} [skip ci]"
        git push origin "${CHART_REPO_BRANCH}"
      fi

# -----------------------------------------------------------------------------
# ④  ArgoCD sync 트리거
#     (ArgoCD auto-sync가 켜져 있으면 즉시 반영용, 꺼져 있으면 이 잡이 배포)
# -----------------------------------------------------------------------------
argocd-sync:
  stage: deploy
  image: quay.io/argoproj/argocd:latest # argocd CLI 포함
  needs: ["update-manifest"]
  # 운영(prd) 안전이 필요하면 아래 주석 해제하여 수동 승인으로:
  # rules:
  #   - if: '$CI_COMMIT_BRANCH == "main"'
  #     when: manual
  script:
    - argocd app sync "${ARGOCD_APP}"
      --server "${ARGOCD_SERVER}"
      --auth-token "${ARGOCD_AUTH_TOKEN}"
      --grpc-web
    - argocd app wait "${ARGOCD_APP}"
      --server "${ARGOCD_SERVER}"
      --auth-token "${ARGOCD_AUTH_TOKEN}"
      --grpc-web
      --health --timeout 300
```

---

## 5. 단계별 설명

### ① + ② `build-and-push` — docker CLI (DinD)

- `image: docker:27` + `services: docker:27-dind` 로 **Docker-in-Docker** 환경을 구성합니다. `DOCKER_TLS_CERTDIR: "/certs"` 로 클라이언트↔데몬 TLS가 설정됩니다.
- `docker login` 으로 Harbor robot 계정 인증 → `docker build` 로 Ray 이미지 빌드 → `docker push` 로 적재.
- 태그는 `$CI_COMMIT_SHORT_SHA`(short hash)와 `latest` 두 개를 부여합니다.

### ③ `update-manifest` — chart repo 태그 갱신

- `GIT_STRATEGY: none` 으로 앱 소스 대신 **차트 repo만** 토큰 인증으로 클론.
- `yq` 로 values의 `image.tag` 를 short hash로 갱신, 변경 시에만 커밋·push.
- 커밋 메시지의 `[skip ci]` 로 **차트 repo 자체 파이프라인 무한 루프 방지**.

### ④ `argocd-sync` — 배포 트리거

- `argocd app sync` 로 동기화, `argocd app wait --health` 로 정상화까지 대기(실패 시 파이프라인 실패).

---

## 6. 주의사항

| 항목                     | 내용                                                                                                                                                                             |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DinD 권한**            | `docker:dind` 서비스는 **privileged 모드 러너**가 필요합니다(Kaniko 대비 보안상 부담↑). 사내 정책상 privileged가 불가하면 Kaniko/BuildKit 또는 socket-binding 러너를 검토하세요. |
| **auto-sync와 ④의 관계** | ArgoCD auto-sync가 켜져 있으면 ③의 git 변경만으로도 배포됩니다. 이때 ④는 **즉시 반영(강제 sync)** 용입니다.                                                                      |
| **운영(prd) 게이트**     | prd는 `argocd-sync`를 `when: manual` 로 바꿔 수동 승인 권장.                                                                                                                     |
| **유저 RBAC 배포**       | "유저의 ArgoCD RBAC에 따른 배포"가 필요하면 `--auth-token`에 서비스 토큰 대신 **유저 토큰**을 쓰거나 GitLab Protected Environment로 그룹 게이트(별도 설계 문서 참조).            |
| **시크릿 노출**          | 모든 토큰/비밀번호는 masked 변수로. chart repo 클론 URL의 토큰도 로그 노출 주의.                                                                                                 |

---

## 7. 요약

- **변경점**: 이미지 빌드·push를 **docker CLI(DinD)** 로 전환. `docker login → docker build → docker push` 흐름.
- **통합**: `Dockerfile` + `.gitlab-ci.yml` + 단계별 설명을 한 문서로 정리.
- **파이프라인**: ① Ray 이미지 빌드 → ② Harbor push → ③ 별도 Helm chart repo의 `image.tag`(short hash) 갱신 → ④ ArgoCD sync.
- **핵심 주의**: DinD는 privileged 러너 필요, `[skip ci]`로 차트 repo 루프 방지, prd는 수동 승인 권장.
