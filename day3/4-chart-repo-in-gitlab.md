# GitLab에 Helm Chart Repo 만들기 — Git 차트 소스 방식

> application manifest를 **Helm 차트로 GitLab 프로젝트에 두고, ArgoCD가 그 Git 저장소의 차트 소스를 직접 렌더링해 배포**하는 "Git 차트 소스 방식"의 구성 방법을 정리합니다.

---

## 1. Git 차트 소스 방식이란 (vs 패키지 방식)

|                   | **Git 차트 소스 방식**(본 문서)                                         | 패키지 차트 repo 방식                              |
| ----------------- | ----------------------------------------------------------------------- | -------------------------------------------------- |
| 저장 형태         | Git에 **차트 소스**(Chart.yaml/templates/values) 그대로                 | `helm package`한 **.tgz**를 Helm 레지스트리에 발행 |
| ArgoCD 소스 타입  | **Git**(repoURL + path) — ArgoCD가 내부적으로 `helm template` 렌더      | Helm repo(chart+version)                           |
| CI에 publish 단계 | **불필요**(values만 커밋)                                               | `helm package`+push 필요                           |
| GitOps 순수성     | **높음** — 배포 상태(차트+values+버전)가 전부 Git에 고정, revert로 롤백 | 버전 범위 사용 시 약화 가능                        |

> 핵심: 이 방식에서 "chart repo"란 **차트 소스 파일을 담은 평범한 GitLab Git 저장소**입니다. ArgoCD가 그 Git을 pull해 Helm으로 렌더링합니다.

---

## 2. 저장소(프로젝트) 구성

### 2.1 프로젝트 생성

GitLab에서 앱 코드와 **분리된** 별도 프로젝트를 만듭니다. 예: `platform/app-manifests`.

- GitLab UI: New project → Create blank project → 이름 `app-manifests`, 그룹 `platform`.
- 또는 CLI: `glab repo create platform/app-manifests --private`.

### 2.2 모노 vs 앱별 — 구조 선택

| 전략                               | 장점                                     | 단점                    |
| ---------------------------------- | ---------------------------------------- | ----------------------- |
| **모노레포**(여러 앱 차트 한 repo) | 일괄 관리·공통 라이브러리 차트 공유 쉬움 | 권한 분리·소유권이 굵음 |
| **앱별 repo**                      | 팀/앱 단위 소유권·RBAC 명확              | repo 수 증가            |

> web/was/db처럼 팀 경계가 뚜렷하면 앱별 repo, 한 팀이 여럿 관리하면 모노레포가 편합니다. 아래는 **모노레포 + 환경별 values** 예시입니다.

### 2.3 디렉터리 구조 (권장)

```
app-manifests/
├── charts/
│   ├── web/
│   │   ├── Chart.yaml
│   │   ├── values.yaml          # 기본값
│   │   ├── values-dev.yaml      # 환경 오버라이드
│   │   ├── values-stg.yaml
│   │   ├── values-prod.yaml
│   │   ├── .helmignore
│   │   └── templates/
│   │       ├── _helpers.tpl
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── ingress.yaml      # 또는 httproute.yaml (Gateway API)
│   │       ├── configmap.yaml
│   │       └── hpa.yaml
│   ├── was/
│   └── db/
└── README.md
```

> 환경값(values-dev/stg/prod)을 **차트 디렉터리 안**에 두면 ArgoCD의 `valueFiles`가 차트 경로 기준 상대경로로 단순하게 참조됩니다.

---

## 3. 차트 파일 작성

### 3.1 `Chart.yaml`

```yaml
apiVersion: v2
name: web
description: web application manifests
type: application
version: 0.1.0 # 차트 자체 버전(템플릿 구조 변경 시 증가)
appVersion: "1.0.0" # 앱 버전(보통 이미지 태그와 연동)
```

### 3.2 `values.yaml` (기본값 — 이미지는 Harbor 참조)

```yaml
replicaCount: 2

image:
  repository: harbor.example.com/web/my-app
  tag: "latest" # 환경별/CI에서 오버라이드
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: harbor-cred # Harbor robot 계정 시크릿

service:
  type: ClusterIP
  port: 80

resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits: { cpu: 500m, memory: 512Mi }

ingress:
  enabled: false
```

### 3.3 `templates/deployment.yaml` (요점)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: { { include "web.fullname" . } }
  labels: { { - include "web.labels" . | nindent 4 } }
spec:
  replicas: { { .Values.replicaCount } }
  selector:
    matchLabels: { { - include "web.selectorLabels" . | nindent 6 } }
  template:
    metadata:
      labels: { { - include "web.selectorLabels" . | nindent 8 } }
    spec:
      imagePullSecrets: { { - toYaml .Values.imagePullSecrets | nindent 8 } }
      containers:
        - name: { { .Chart.Name } }
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: { { .Values.image.pullPolicy } }
          ports:
            - containerPort: { { .Values.service.port } }
          resources: { { - toYaml .Values.resources | nindent 12 } }
```

### 3.4 환경별 오버라이드 예 (`values-prod.yaml`)

```yaml
replicaCount: 4
image:
  tag: "1.4.2" # 운영은 고정 태그(불변)
resources:
  requests: { cpu: 250m, memory: 256Mi }
ingress:
  enabled: true
```

---

## 4. 로컬 검증 (커밋 전 필수)

```bash
helm lint charts/web
helm template web charts/web -f charts/web/values-prod.yaml   # 렌더 결과 확인
helm install web charts/web -f charts/web/values-dev.yaml --dry-run --debug
```

검증이 끝나면 커밋·푸시합니다.

```bash
git add charts/web && git commit -m "feat(web): initial chart" && git push
```

---

## 5. (선택) CI로 차트 검증 + 이미지 태그 갱신

manifest repo의 CI에서 차트를 lint하고, 앱 CI가 새 이미지를 빌드하면 이 repo의 values 태그를 갱신(커밋)하게 할 수 있습니다.

```yaml
# app-manifests 의 .gitlab-ci.yml
lint-charts:
  image: harbor.example.com/proxy/alpine/helm:latest
  script:
    - for c in charts/*/; do helm lint "$c"; done

# 앱 repo CI가 새 이미지 SHA로 dev values 태그를 갱신(예: API/trigger)
bump-dev-tag:
  rules: [{ if: "$NEW_IMAGE_TAG" }]
  script:
    - yq -i '.image.tag = strenv(NEW_IMAGE_TAG)' charts/web/values-dev.yaml
    - git commit -am "deploy(web/dev): $NEW_IMAGE_TAG" && git push
```

> 이 커밋이 곧 ArgoCD의 배포 트리거가 됩니다(원하는 상태가 Git에서 바뀜).

---

## 6. ArgoCD 연동 (Git + Helm 소스)

### 6.1 GitLab 저장소를 ArgoCD에 등록

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-manifests-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: https://gitlab.example.com/platform/app-manifests.git
  username: <deploy-token-user> # GitLab Deploy Token(read_repository)
  password: <deploy-token>
```

### 6.2 Application 정의 — Git 경로의 차트를 Helm으로 렌더

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web-prod
  namespace: argocd
spec:
  project: web # 앞서 구성한 프로젝트별 RBAC와 연결
  source:
    repoURL: https://gitlab.example.com/platform/app-manifests.git
    targetRevision: main # 브랜치/태그/커밋 (운영은 태그/커밋 고정 권장)
    path: charts/web # 차트 디렉터리
    helm:
      releaseName: web
      valueFiles:
        - values-prod.yaml # 차트 경로 기준 상대경로
  destination:
    server: https://kubernetes.default.svc
    namespace: web
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: ["CreateNamespace=true"]
```

> ArgoCD는 `path`에 `Chart.yaml`이 있으면 자동으로 **Helm 차트로 인식해 렌더링**합니다. `targetRevision`을 운영에서 **고정(태그/커밋)** 하면 "지금 prod에 무엇이 떴는지"가 Git에 명확히 남아 감사·롤백이 강해집니다(GitOps 순수성).

### 6.3 다중 환경을 한 번에 — ApplicationSet

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: web
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - { env: dev, rev: main }
          - { env: stg, rev: main }
          - { env: prod, rev: v1.4.2 } # 운영만 고정
  template:
    metadata:
      name: "web-{{env}}"
    spec:
      project: web
      source:
        repoURL: https://gitlab.example.com/platform/app-manifests.git
        targetRevision: "{{rev}}"
        path: charts/web
        helm:
          valueFiles: ["values-{{env}}.yaml"]
      destination:
        server: https://kubernetes.default.svc
        namespace: "web-{{env}}"
      syncPolicy:
        automated: { prune: true, selfHeal: true }
```

---

## 7. 업데이트·배포 흐름

```mermaid
flowchart LR
  ci["앱 CI<br/>(이미지 → Harbor)"] -->|values 태그 갱신 커밋| repo["app-manifests<br/>(Git 차트 소스)"]
  dev["개발자<br/>(차트/values 수정)"] -->|commit/MR| repo
  repo -->|pull/감지| argo["ArgoCD<br/>(helm template 렌더)"]
  argo -->|sync·self-heal| k8s["RKE2 클러스터"]
```

1. 개발자가 차트/values를 수정하거나, 앱 CI가 새 이미지 태그를 values에 커밋.
2. ArgoCD가 Git 변경을 감지 → 차트를 렌더 → diff → sync.
3. 누가 클러스터를 수동 변경해도 self-heal로 Git 상태로 복구. 문제가 생기면 **git revert → 자동 롤백**.

---

## 8. 버전·브랜치 전략 권장

| 환경     | targetRevision     | values                                |
| -------- | ------------------ | ------------------------------------- |
| dev      | `main`(자동 추종)  | values-dev.yaml (CI가 태그 자동 갱신) |
| stg      | `main` 또는 태그   | values-stg.yaml                       |
| **prod** | **태그/커밋 고정** | values-prod.yaml (고정 태그, MR 승인) |

- 차트 **템플릿 구조**가 바뀌면 `Chart.yaml`의 `version` 증가.
- 운영 배포는 **불변 이미지 태그 + 고정 targetRevision + MR 리뷰**로 게이트.
- 민감정보는 values에 평문 금지 → **SOPS/Sealed Secrets/External Secrets Operator**.

---

## 9. 요약

- **Git 차트 소스 방식**은 GitLab 프로젝트에 Helm **차트 소스**(Chart.yaml/templates/values)를 그대로 두고, ArgoCD가 그 Git 경로를 **Helm으로 렌더링**해 배포하는 방식입니다(별도 패키지 발행 불필요).
- **구성**: ① 분리된 GitLab 프로젝트 생성 → ② `charts/<app>/`에 표준 Helm 구조 + 환경별 values → ③ `helm lint/template`로 검증·커밋 → ④ ArgoCD에 Git repo 등록 + Application(`path`, `helm.valueFiles`) → ⑤ (선택) CI가 values 태그 갱신.
- **장점**: 배포 상태(차트+values+버전)가 전부 Git에 고정되어 **감사·롤백·GitOps 순수성**이 높고, CI에 publish 단계가 없어 단순.
- **권장**: 운영은 `targetRevision` 고정 + MR 게이트, 멀티환경은 ApplicationSet, 시크릿은 암호화 솔루션.

> 한 줄 결론: GitLab에 차트 소스를 담은 평범한 Git 프로젝트를 만들고 ArgoCD를 Git+Helm 소스로 연결하면, 별도 패키지 레지스트리 없이도 "원하는 상태가 전부 Git에 있는" 가장 GitOps다운 manifest 관리가 됩니다.
