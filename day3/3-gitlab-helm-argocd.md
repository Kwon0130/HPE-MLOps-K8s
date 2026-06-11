# GitLab CI + Nexus + Harbor + GitLab Helm Chart Repo + ArgoCD 구현 가이드

> 제시하신 구성 — **CI는 GitLab CI만**, 의존성은 **Nexus proxy repo**, 이미지는 **Harbor**, manifest는 **GitLab의 Helm chart repo 프로젝트**, CD는 **ArgoCD가 그 chart repo를 연동해 자동 배포** — 의 상세 구현 방법과 장단점을 정리합니다.

---

## 1. 전체 아키텍처

```mermaid
flowchart LR
  dev["개발자"] -->|push| app["앱 소스 repo<br/>(GitLab)"]

  subgraph CI["GitLab CI (.gitlab-ci.yml)"]
    deps["의존성 설치<br/>(Nexus proxy)"]
    img["이미지 빌드<br/>(Kaniko/BuildKit)"]
    chart["helm package<br/>+ 버전 bump"]
  end

  nexus["Nexus<br/>(npm/pypi/maven proxy)"]
  harbor["Harbor<br/>(private registry)"]
  charts["GitLab Helm Chart Repo<br/>(별도 project / Package Registry)"]

  app --> deps
  nexus -.패키지 캐시 제공.-> deps
  deps --> img -->|push| harbor
  img --> chart -->|publish .tgz| charts

  subgraph CD["CD"]
    argo["ArgoCD"]
  end
  charts -->|Helm repo 연동/감지| argo
  harbor -.이미지 pull.-> k8s["Kubernetes (RKE2)"]
  argo -->|배포·self-heal| k8s
  k8s -.관측.-> obs["Prometheus/Loki"]
```

흐름 요약: **GitLab CI가 Nexus에서 의존성을 받아 빌드 → 이미지는 Harbor에, Helm 차트는 GitLab chart repo에 발행 → ArgoCD가 그 차트 repo를 연동해 클러스터에 자동 배포.**

---

## 2. 단계별 구현

### 2.1 CI: GitLab CI 단독

```yaml
# .gitlab-ci.yml
stages: [test, build-image, package-chart, publish-chart]

variables:
  IMAGE: harbor.example.com/web/my-app:$CI_COMMIT_SHORT_SHA
  CHART_VERSION: 1.0.$CI_PIPELINE_IID # 차트 버전 자동 증가

# (1) 의존성 설치·테스트 — Nexus proxy 사용
test:
  stage: test
  image: harbor.example.com/proxy/python:3.12 # 베이스도 Harbor proxy/Nexus 경유 가능
  script:
    - pip install -r requirements.txt --index-url $NEXUS_PYPI_URL
    - pytest

# (2) 이미지 빌드·Harbor push (Kaniko, rootless)
build-image:
  stage: build-image
  image: { name: gcr.io/kaniko-project/executor:debug, entrypoint: [""] }
  script:
    - echo "{\"auths\":{\"harbor.example.com\":{\"auth\":\"$HARBOR_AUTH\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor --context $CI_PROJECT_DIR --dockerfile Dockerfile --destination $IMAGE

# (3) Helm 차트 패키징 (이미지 태그를 appVersion으로)
package-chart:
  stage: package-chart
  image: harbor.example.com/proxy/alpine/helm:latest
  script:
    - helm package ./chart --version $CHART_VERSION --app-version $CI_COMMIT_SHORT_SHA
  artifacts:
    paths: ["my-app-$CHART_VERSION.tgz"]

# (4) GitLab Helm chart repo(project)에 발행
publish-chart:
  stage: publish-chart
  script:
    - 'curl --request POST --form "chart=@my-app-$CHART_VERSION.tgz"
      --user gitlab-ci-token:$CI_JOB_TOKEN
      "https://gitlab.example.com/api/v4/projects/$CHART_PROJECT_ID/packages/helm/api/stable/charts"'
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

> CI의 끝은 클러스터 배포가 아니라 **"이미지(Harbor) + 차트(GitLab chart repo) 발행"** 입니다. 배포는 ArgoCD가 담당 → GitOps 분리 유지.

### 2.2 Nexus proxy repo로 의존성 수급

Nexus에 **proxy 타입** repo를 만들어 업스트림(npmjs/pypi/Maven Central/Docker Hub)을 캐시합니다.

| 패키지                 | CI 설정 방법                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------- |
| pip                    | `--index-url https://nexus.example.com/repository/pypi-proxy/simple` (또는 `pip.conf`) |
| npm                    | `.npmrc`: `registry=https://nexus.example.com/repository/npm-group/`                   |
| maven                  | `settings.xml`의 `<mirror>`를 Nexus group으로                                          |
| 컨테이너 베이스 이미지 | Nexus docker proxy 또는 **Harbor proxy cache** 프로젝트 경유                           |

> **group repo** 패턴 권장: `proxy(업스트림 캐시) + hosted(사내 패키지)`를 하나의 group으로 묶어 CI는 group URL 하나만 바라보게 합니다. 자격증명은 CI 변수(`NEXUS_*`)로 주입.

### 2.3 Harbor에 이미지 적재

- CI는 **robot account**로 Harbor에 로그인(위 `HARBOR_AUTH`).
- Harbor 기능 활용: **Trivy 취약점 스캔(push 시)**, **Cosign 서명·검증 정책**, **프로젝트별 RBAC·쿼터**, **복제(replication)**, **proxy cache**.
- 권장: "취약점 임계 초과/미서명 이미지 pull 차단" 정책으로 공급망 보안 강화.

### 2.4 manifest를 GitLab Helm Chart Repo로 관리

- **앱 코드와 분리된 별도 GitLab 프로젝트**에 차트를 둡니다. 두 가지 방식:

| 방식                                    | 설명                                                                   | ArgoCD 소스 타입 |
| --------------------------------------- | ---------------------------------------------------------------------- | ---------------- |
| **A. 패키지 차트 repo** (제시하신 방식) | CI가 `helm package` → GitLab **Package Registry(Helm)** 에 `.tgz` 발행 | **Helm repo**    |
| B. Git 차트 소스                        | 차트 소스(Chart.yaml/templates)를 Git에 두고 ArgoCD가 렌더             | Git              |

- 제시하신 "helm chart repo용 project"는 **A(패키지 차트 repo)** 에 해당합니다. 차트 버전은 **불변(immutable)** 으로 관리(매 빌드 버전 증가)하는 것이 핵심입니다.

### 2.5 CD: ArgoCD ↔ GitLab Helm Chart Repo 연동

**(1) ArgoCD에 GitLab Helm repo 등록** (repository secret)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: gitlab-helm-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: helm
  name: gitlab-charts
  url: https://gitlab.example.com/api/v4/projects/<CHART_PROJECT_ID>/packages/helm/stable
  username: <deploy-token-user>
  password: <deploy-token>
```

**(2) Application 정의**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app-prod
  namespace: argocd
spec:
  project: web # 앞서 구성한 프로젝트별 RBAC와 연결
  source:
    repoURL: https://gitlab.example.com/api/v4/projects/<CHART_PROJECT_ID>/packages/helm/stable
    chart: my-app
    targetRevision: 1.4.2 # ← 자동 배포 전략의 핵심 (아래 3장)
    helm:
      values: |
        image:
          repository: harbor.example.com/web/my-app
          tag: <sha>
  destination:
    server: https://kubernetes.default.svc
    namespace: my-app
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

---

## 3. ⭐ "자동 배포" 전략과 GitOps 정합성 (이 설계의 핵심 의사결정)

ArgoCD가 GitLab chart repo의 **새 차트 버전을 자동으로 배포**하게 하는 방식은 두 갈래이며, 트레이드오프가 분명합니다.

| 전략                          | 구현                                                                                    | 장점                                                         | 단점                                                                        |
| ----------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------- |
| **(가) 버전 범위/와일드카드** | `targetRevision: ">=1.0.0"` 또는 `*`                                                    | 새 차트 발행 시 ArgoCD가 폴링해 **자동 최신 배포**           | **무엇이 배포됐는지 Git에 고정되지 않음** → 감사·롤백 약화(GitOps 순수성 ↓) |
| **(나) 고정 버전 + Git 갱신** | `targetRevision`을 고정, CI가 별도 "release repo"의 Application 버전을 PR/commit로 갱신 | **배포 버전이 Git에 명시** → 감사·롤백 강함(GitOps 순수성 ↑) | 한 단계(버전 bump 커밋) 추가                                                |

> 제시하신 "argocd가 자동으로 배포"를 그대로 구현하려면 **(가)** 가 가장 단순합니다. 다만 운영(prod)에서는 "지금 prod에 뭐가 떠 있나"를 Git에서 추적·롤백하기 어려워지는 약점이 있습니다. 운영은 **(나)** 또는 "dev=자동(가) / stg·prod=고정(나)+승인" 혼합을 권장합니다.

---

## 4. 장점

| 분류            | 장점                                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| 단순성          | CI 도구가 GitLab 하나 → 소스·CI·차트 repo를 한 플랫폼에서 일원화                                           |
| 의존성          | Nexus proxy로 **빌드 캐시·속도·업스트림 장애 내성**, 단일 egress로 **거버넌스/폐쇄망 친화**                |
| 레지스트리      | Harbor의 **RBAC·취약점 스캔·서명·복제·쿼터** → GitLab 내장 레지스트리보다 엔터프라이즈/멀티클러스터에 강함 |
| 관심사 분리     | 앱 코드 / 이미지 / 차트(배포 아티팩트)가 깔끔히 분리, 차트가 **버전화된 재사용 단위**                      |
| 표준성          | Helm 차트 repo + ArgoCD = 표준적이고 이식성 높은 배포                                                      |
| CD 품질         | ArgoCD의 self-heal·prune·UI·**Keycloak OIDC RBAC**(앞서 구성)·롤백                                         |
| 온프레미스 적합 | Nexus·Harbor·ArgoCD 모두 자체호스팅 가능 → 데이터 주권·폐쇄망 대응                                         |

---

## 5. 단점 / 주의점

| 분류           | 내용                                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------------- |
| 운영 복잡도    | Nexus·Harbor·ArgoCD·GitLab(앱+차트 2개 프로젝트) → 각각 **HA·백업·하드닝·업그레이드** 필요(컴포넌트 多) |
| GitOps 순수성  | 차트 repo 소스 + 버전 범위(가) 사용 시 **"배포된 버전"이 Git에 고정 안 됨** → 감사·롤백 약화 (3장 참조) |
| 버전 일관성    | 매 빌드 **차트 버전 자동 증가** 규율 필수, 이미지 태그 ↔ appVersion ↔ chart version 정합 관리           |
| 자격증명 다수  | Nexus·Harbor robot·GitLab deploy token·ArgoCD repo 자격증명 → **관리·정기 회전** 부담                   |
| 차트 불변성    | GitLab Helm registry에 **동일 버전 덮어쓰기** 가능 여부·정책 확인(불변 유지 권장)                       |
| 자동 감지 한계 | ArgoCD는 Helm repo의 새 버전을 **폴링 + targetRevision 설정**이 있어야 자동 반영(자동의 전제 설정 필요) |
| 초기 의존성    | Nexus proxy는 최초 1회 업스트림 접근 필요(완전 미러링 전까지)                                           |
| 비용/운영      | Nexus(Pro 기능)·Harbor·ArgoCD 운영 인력                                                                 |

---

## 6. 보완 권장 (강의 자료용 베스트 프랙티스)

1. **운영 환경은 고정 버전(나)** — dev는 자동(가)로 빠르게, stg/prod는 버전 고정 + MR 승인 게이트.
2. **이미지·차트 서명** — Harbor + Cosign으로 서명, ArgoCD/정책으로 검증된 것만 배포.
3. **시크릿 분리** — values의 민감정보는 **SOPS/Sealed Secrets/External Secrets Operator**로(차트/Git에 평문 금지).
4. **Harbor를 차트 OCI 레지스트리로도** 사용 가능 — 이미지와 차트를 한 레지스트리(OCI)로 통일하는 대안도 검토(다만 제시하신 GitLab chart repo 방식도 충분히 유효).
5. **불변 태그** — 이미지 태그에 `latest` 금지, 커밋 SHA/시맨틱 버전 사용.
6. **ApplicationSet** — 멀티클러스터(common/stg/dev) 동일 앱 배포를 템플릿화.

---

## 7. 요약

- **구현**: GitLab CI가 ① Nexus proxy로 의존성 수급 → ② Kaniko로 이미지 빌드해 **Harbor** push → ③ `helm package` 후 **GitLab Helm chart repo(Package Registry)** 에 발행 → ④ **ArgoCD가 그 Helm repo를 등록·연동**해 자동 sync.
- **자동 배포의 핵심 결정**: targetRevision을 **범위/와일드카드(자동·단순)** 로 둘지 **고정+Git 갱신(감사·롤백 강함)** 으로 둘지. 운영은 후자(또는 혼합) 권장.
- **장점**: 단일 CI 플랫폼·의존성 캐시/거버넌스·엔터프라이즈 레지스트리·관심사 분리·표준 Helm 배포·자체호스팅 적합.
- **단점**: 컴포넌트가 많아 운영 복잡, 차트 repo 자동버전 시 GitOps 순수성 약화, 다수 자격증명·버전 정합 관리 필요.

> 한 줄 결론: 제시하신 설계는 **각 영역(의존성=Nexus, 이미지=Harbor, 차트=GitLab, 배포=ArgoCD)을 best-of-breed로 분리한 견고한 온프레미스 구성**입니다. 핵심 보완점은 "ArgoCD가 어떤 차트 버전을 배포할지"를 운영에서 **Git에 고정해 감사·롤백 가능성을 지키는 것**입니다.
