# GitLab 기반 GitOps CI/CD: CI 단계와 CD 단계 구현 및 툴체인

> GitOps 개념(Git이 단일 진실, 에이전트가 pull해 지속 조정)을 GitLab 기반으로 구현할 때, **CI 단계**(아티팩트 생성·검증·원하는 상태 선언)와 **CD 단계**(클러스터를 원하는 상태로 수렴)를 나누어 구현 방법과 툴체인을 정리합니다.

---

## 1. 큰 그림 — CI와 CD의 경계는 "Git"

GitOps에서 가장 중요한 원칙은 **CI가 클러스터에 직접 배포하지 않는다**는 것입니다. CI는 "이미지 빌드 + 원하는 상태(매니페스트) 갱신"까지만 하고, **배포는 CD 에이전트가 Git을 pull해서** 수행합니다.

```mermaid
flowchart LR
  dev["개발자"] -->|push| app["앱 소스 repo"]
  subgraph CI["CI 단계 (GitLab CI)"]
    build["빌드/테스트/스캔/서명"]
    reg["GitLab Container Registry<br/>(이미지 push)"]
  end
  app --> build --> reg
  build -->|이미지 태그 갱신 MR| cfg["배포(매니페스트) repo"]
  subgraph CD["CD 단계 (GitOps pull)"]
    agent["GitLab Agent(agentk)+Flux<br/>또는 ArgoCD"]
  end
  cfg -->|pull/reconcile| agent
  reg -.이미지 pull.-> k8s["Kubernetes 클러스터"]
  agent -->|배포·self-heal| k8s
  k8s -.관측.-> obs["Prometheus/Loki"]
```

| 단계   | 책임                                                          | 끝나는 지점                                |
| ------ | ------------------------------------------------------------- | ------------------------------------------ |
| **CI** | 코드 → 검증된 **이미지** + 갱신된 **원하는 상태(매니페스트)** | 레지스트리에 이미지, Git에 매니페스트 변경 |
| **CD** | Git의 원하는 상태를 클러스터에 **수렴(pull)**                 | 클러스터 실제 상태 = Git                   |

---

## 2. CI 단계 — GitLab CI

### 2.1 목표

코드를 받아 **빌드 → 테스트 → 보안 스캔 → 이미지 빌드/서명 → 레지스트리 push → 원하는 상태 갱신**까지 자동화. **클러스터 배포는 하지 않음.**

### 2.2 파이프라인 구조

```mermaid
flowchart LR
  s1["lint/validate"] --> s2["test<br/>(unit/integration)"]
  s2 --> s3["build image<br/>(Kaniko/BuildKit)"]
  s3 --> s4["scan<br/>(SAST/의존성/컨테이너)"]
  s4 --> s5["sign<br/>(cosign)"]
  s5 --> s6["push → Registry"]
  s6 --> s7["update manifest<br/>(태그 갱신 MR/commit)"]
```

### 2.3 툴체인

| 영역            | 도구                                                           | 비고                                      |
| --------------- | -------------------------------------------------------------- | ----------------------------------------- |
| 파이프라인 정의 | **`.gitlab-ci.yml`**                                           | stages·jobs·rules 선언                    |
| 실행기          | **GitLab Runner** (Kubernetes executor 권장)                   | 클러스터 안에서 잡 실행                   |
| 컨테이너 빌드   | **Kaniko / BuildKit / Buildah**                                | K8s에서 **rootless 빌드**(DinD/특권 회피) |
| 레지스트리      | **GitLab Container Registry**(내장)                            | 프로젝트별 통합                           |
| 테스트          | 언어별 테스트·커버리지                                         |                                           |
| 보안 스캔       | **SAST·Dependency·Container Scanning(Trivy)·Secret Detection** | GitLab 내장 템플릿 활용                   |
| 이미지 서명     | **cosign**                                                     | 서명·검증으로 공급망 보안                 |
| 매니페스트 갱신 | 스크립트(yq/kustomize edit) 또는 OCI 아티팩트                  | 원하는 상태 선언                          |

### 2.4 예시 `.gitlab-ci.yml` (요점)

```yaml
stages: [test, build, scan, release, update-manifest]

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

unit-test:
  stage: test
  script: ["make test"]

# Kaniko로 rootless 이미지 빌드 + push
build-image:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [""]
  script:
    - /kaniko/executor
      --context "$CI_PROJECT_DIR"
      --dockerfile "$CI_PROJECT_DIR/Dockerfile"
      --destination "$IMAGE"

container-scan:
  stage: scan
  script: ["trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE"]

sign-image:
  stage: release
  script: ["cosign sign --yes $IMAGE"] # 서명(키리스/키 기반)

# 배포 repo의 이미지 태그를 갱신 → 이것이 CD의 트리거(원하는 상태 변경)
bump-manifest:
  stage: update-manifest
  script:
    - git clone https://oauth2:$DEPLOY_TOKEN@gitlab.example.com/group/deploy-repo.git
    - cd deploy-repo
    - yq -i '.image.tag = strenv(CI_COMMIT_SHORT_SHA)' overlays/dev/values.yaml
    - git commit -am "deploy: dev → $CI_COMMIT_SHORT_SHA" && git push
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

> 핵심: CI의 마지막은 `kubectl apply`가 **아니라**, **배포 repo의 원하는 상태(이미지 태그) 갱신**입니다. 이것이 GitOps의 분리 원칙입니다.

---

## 3. CD 단계 — GitOps(pull) 배포

### 3.1 GitLab의 현재 권장 방식

GitLab은 **pull 기반 GitOps**를 권장하며, 그 표준 조합은 **GitLab Agent for Kubernetes(agentk) + Flux** 입니다. <cite index="2-1">Flux와 agentk를 함께 사용해야 하며, Flux는 클러스터 상태를 소스와 동기화하고 agentk는 Flux 설정을 단순화하고 클러스터↔GitLab 접근 관리와 GitLab UI에서의 상태 시각화를 제공</cite>합니다. <cite index="1-1">KAS(GitLab Kubernetes Agent)는 Flux를 통한 pull 배포와 GitLab CI/CD를 통한 push 배포를 모두 지원하는 양방향 보안 통합 계층</cite>입니다.

> ⚠️ **현행화 주의(강의 자료용)**: <cite index="4-1">에이전트 설정에 매니페스트 프로젝트를 지정하던 레거시 GitOps 방식은 GitLab 16.2에서 deprecated되었고, Flux 통합을 사용하도록 권고</cite>됩니다. 또한 <cite index="8-1">인증서 기반 Kubernetes 통합은 2026년 5월 GitLab.com에서 sunset되며 GitLab agent for Kubernetes로 마이그레이션이 필요</cite>합니다.

### 3.2 옵션 비교 — Agent+Flux vs ArgoCD

| 항목 | GitLab Agent + Flux                    | ArgoCD                          |
| ---- | -------------------------------------- | ------------------------------- |
| 위치 | GitLab 네이티브 통합                   | 독립 CD(앞서 구성)              |
| 강점 | GitLab UI 통합·즉시 reconcile·접근관리 | 강력한 UI·App-of-apps·OIDC RBAC |
| 구성 | agentk + Flux 컨트롤러                 | Application/ApplicationSet      |
| 적합 | GitLab 중심 일원화                     | 멀티클러스터 가시성·기존 자산   |

> 둘 다 정당한 GitOps CD입니다. **GitLab 일원화**를 원하면 Agent+Flux, 앞서 구축한 **ArgoCD(+Keycloak RBAC)** 자산을 살리려면 ArgoCD를 그대로 CD로 두고 GitLab CI만 연결해도 됩니다.

### 3.3 구현 — GitLab Agent + Flux

```mermaid
flowchart LR
  cfg["배포 repo (원하는 상태)"]
  kas["KAS (GitLab 서버측)"]
  agentk["agentk (클러스터 내)"]
  flux["Flux 컨트롤러<br/>(source/kustomize/helm/notification)"]
  k8s["클러스터"]

  agentk <--> kas
  kas <--> cfg
  agentk --> flux
  cfg -->|GitRepository/OCIRepository| flux
  flux -->|Kustomization/HelmRelease 적용| k8s
  cfg -.push 시 즉시 트리거.-> agentk
```

구성 절차(요지):

1. **에이전트 등록·설치**: 배포 repo에 agent 설정을 두고 `glab cluster agent bootstrap`으로 등록 → agentk를 Helm으로 클러스터에 설치.
2. **Flux 부트스트랩**: `flux bootstrap gitlab --hostname=... --owner=... --repository=... --path=clusters/dev --deploy-token-auth`.
3. **소스·동기화 정의**: `GitRepository`(또는 `OCIRepository`) + `Kustomization`/`HelmRelease`로 무엇을 어디에 배포할지 선언.
4. **즉시 reconcile**: <cite index="2-1">agentk가 GitLab 프로젝트를 참조하는 Flux GitRepository를 감지해 Receiver를 구성하고, git push를 감지하면 Receiver가 트리거되어 Flux가 즉시 클러스터를 조정</cite> → push→배포 지연 단축.

### 3.4 구현 — ArgoCD (대안, 기존 자산 활용)

```yaml
# ArgoCD Application: GitLab 배포 repo를 소스로
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-dev
  namespace: argocd
spec:
  project: web
  source:
    repoURL: https://gitlab.example.com/group/deploy-repo.git
    targetRevision: main
    path: overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

### 3.5 환경 승격 (dev → stg → prod)

배포 repo의 `overlays/{dev,stg,prod}`에서 **대상 환경 경로의 이미지 태그를 바꾸는 MR**로 승격. CI는 dev 경로를 자동 갱신, stg/prod는 **수동 승인 MR**로 게이트.

### 3.6 운영 베스트 프랙티스 (GitLab 권고)

<cite index="5-1">클러스터당 단일 GitLab 에이전트 설치를 권장하고, 매니페스트 저장·조회에 Flux OCIRepository 사용을 고려하며, GitLab 파이프라인에서 OCI 이미지를 빌드·push하고, 파이프라인에서 즉시 GitOps reconcile를 트리거해 피드백 루프를 단축하며, 생성한 OCI 이미지를 서명하고 Flux가 검증한 이미지만 배포하고, Flux의 매니페스트 접근 키와 에이전트 등록 토큰을 정기적으로 교체</cite>하는 것이 권장됩니다.

---

## 4. push 기반(파이프라인 배포)은 언제?

<cite index="5-1">GitLab은 운영 배포에 GitOps(pull 기반)를 권장하지만, GitOps로 전환이 어렵거나 (대개 비운영) 특정 사유가 있는 경우 파이프라인 기반 접근도 사용</cite>할 수 있습니다. 즉 **개발/임시 환경**에서는 에이전트의 CI/CD 터널을 통해 파이프라인이 직접 배포할 수 있으나, **운영은 pull 기반 GitOps**가 원칙입니다.

---

## 5. 시크릿·보안

- **시크릿**: Git에 평문 금지 → **SOPS / Sealed Secrets / External Secrets Operator**.
- **공급망**: cosign 서명 + Flux/정책으로 **검증된 이미지만 배포**.
- **토큰 회전**: 배포 토큰·에이전트 등록 토큰 정기 교체.
- **접근통제**: GitLab protected branches/environments + (ArgoCD 사용 시) Keycloak OIDC RBAC.

---

## 6. 요약

- **경계는 Git**: CI는 "검증된 이미지 + 원하는 상태(매니페스트) 갱신"까지, CD는 "Git을 pull해 클러스터를 수렴". CI가 직접 배포하지 않는 것이 GitOps의 핵심.
- **CI 툴체인**: `.gitlab-ci.yml` + GitLab Runner(K8s executor) + Kaniko/BuildKit + GitLab Registry + 보안 스캔(SAST/Trivy 등) + cosign 서명 → 마지막에 배포 repo 태그 갱신.
- **CD 툴체인**: GitLab 권장은 **Agent(agentk)+Flux**(즉시 reconcile·UI 통합), 또는 기존 **ArgoCD**(App/ApplicationSet). 환경별 오버레이로 승격, MR 게이트로 거버넌스.
- **현행화**: 레거시 에이전트 GitOps(16.2 deprecated)·인증서 기반 연동(2026-05 sunset) 대신 **Agent+Flux**로.

> 한 줄 결론: GitLab CI는 이미지와 원하는 상태를 만들고 서명해 레지스트리·배포 repo에 남기고(빌드/검증), CD는 GitLab Agent+Flux(또는 ArgoCD)가 그 Git을 pull해 클러스터를 자가 수렴시키는(배포) 구조로 나누는 것이 GitOps 기반 GitLab CI/CD의 정석입니다.
