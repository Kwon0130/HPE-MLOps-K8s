# 멀티클러스터 GitOps: 유저의 ArgoCD RBAC에 따라 GitLab 파이프라인이 dev/stg/prd로 배포

> 조건: common(관리) 클러스터에 GitLab·Keycloak·ArgoCD가 있고, ArgoCD에 dev/stg/prd 클러스터가 등록되어 있으며, GitLab·ArgoCD는 Keycloak SSO 연동. **GitLab 파이프라인 실행 시, 접속한 유저의 ArgoCD RBAC에 따라** 해당 클러스터로 배포되도록 구현합니다.

---

## 1. 목표와 핵심 난제

요구의 핵심은 **"배포 권한의 판단 주체가 파이프라인의 서비스 계정이 아니라, 파이프라인을 실행한 _유저의_ ArgoCD RBAC"** 라는 점입니다.

- 일반 GitOps에서는 ArgoCD가 **자기 자신의 권한**으로 동기화하므로 "누가 실행했는지"는 권한에 영향을 주지 않습니다.
- 따라서 이 요구를 만족하려면 **유저의 신원(=Keycloak 그룹)이 배포 결정 지점까지 전파**되어, ArgoCD RBAC이 그 유저 기준으로 평가되어야 합니다.

이를 푸는 두 가지 전략을 4장에서 제시합니다. 먼저 공통 기반(2~3장)을 구성합니다.

---

## 2. 전체 토폴로지

```mermaid
flowchart TD
  subgraph COMMON["common 클러스터 (관리/플랫폼)"]
    gl["GitLab"]
    kc["Keycloak (IdP)"]
    argo["ArgoCD"]
  end
  subgraph TARGET["배포 대상 클러스터"]
    dev["dev 클러스터"]
    stg["stg 클러스터"]
    prd["prd 클러스터"]
  end

  gl <-->|OIDC/SAML SSO| kc
  argo <-->|OIDC SSO| kc
  gl -->|파이프라인이 sync 트리거| argo
  argo -->|배포| dev
  argo -->|배포| stg
  argo -->|배포| prd
```

- **common**: 컨트롤 플레인 역할(GitLab·Keycloak·ArgoCD).
- **dev/stg/prd**: ArgoCD가 외부 클러스터로 등록해 배포하는 대상.
- 모든 인증은 Keycloak으로 수렴(GitLab·ArgoCD SSO).

---

## 3. 공통 기반 구성

### 3.1 ArgoCD에 dev/stg/prd 클러스터 등록

```bash
# 각 대상 클러스터를 ArgoCD에 등록 (common의 ArgoCD에서 실행)
argocd cluster add dev-context  --name dev
argocd cluster add stg-context  --name stg
argocd cluster add prd-context  --name prd
```

> 등록되면 ArgoCD에 클러스터별 Secret(서버 URL·자격증명)이 생성됩니다. 선언적으로 관리하려면 `argocd.argoproj.io/secret-type: cluster` 라벨의 Secret으로 정의합니다.

### 3.2 환경별 AppProject (클러스터·소스 경계 강제)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: stg
  namespace: argocd
spec:
  sourceRepos:
    - https://gitlab.example.com/platform/app-manifests.git
  destinations:
    - server: https://stg-cluster-api:6443 # stg 클러스터로만 배포 허용
      namespace: "*"
  clusterResourceWhitelist:
    - { group: "*", kind: "*" }
```

> dev/prd도 동일하게 각자 클러스터만 destination으로 허용 → **프로젝트 단위로 클러스터 경계가 강제**됩니다. (RBAC과 이중 격리)

### 3.3 ApplicationSet — 환경별 Application(destination=각 클러스터)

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
          - { env: dev, server: "https://dev-cluster-api:6443", rev: main }
          - { env: stg, server: "https://stg-cluster-api:6443", rev: main }
          - { env: prd, server: "https://prd-cluster-api:6443", rev: v1.4.2 }
  template:
    metadata:
      name: "web-{{env}}"
    spec:
      project: "{{env}}" # 환경별 AppProject
      source:
        repoURL: https://gitlab.example.com/platform/app-manifests.git
        targetRevision: "{{rev}}"
        path: charts/web
        helm: { valueFiles: ["values-{{env}}.yaml"] }
      destination:
        server: "{{server}}" # ← 각 환경의 대상 클러스터
        namespace: web
      syncPolicy:
        # 자동 동기화는 끄고(아래), 파이프라인이 유저 권한으로 sync 트리거
        automated: null
```

> 클러스터 타깃은 **각 Application의 destination**에 인코딩됩니다. "어느 클러스터로 가느냐"는 어떤 Application(`web-dev`/`web-stg`/`web-prd`)을 sync하느냐로 결정되고, **그 sync 권한이 유저 RBAC으로 통제**됩니다.

### 3.4 Keycloak 그룹 설계

배포 권한을 그룹으로 모델링합니다(환경별, 필요 시 앱별까지).

```
deploy-dev      ← dev 배포 가능 사용자
deploy-stg      ← stg 배포 가능 사용자
deploy-prd      ← prd 배포 가능 사용자  (가장 엄격히 부여)
```

OIDC 클라이언트(`argocd`, `gitlab`)에 **Group Membership 매퍼**로 `groups` 클레임을 주입(앞서 다룬 구성과 동일).

### 3.5 ArgoCD RBAC (policy.csv) — 그룹 → 환경별 sync

```yaml
# argocd-rbac-cm
data:
  scopes: "[groups]"
  policy.default: ""
  policy.csv: |
    # 읽기(전 환경 조회 허용 예시)
    p, role:viewer, applications, get, */*, allow

    # 환경별 배포(sync/수정) 권한
    p, role:dev-deploy, applications, sync, dev/*, allow
    p, role:dev-deploy, applications, override, dev/*, allow
    p, role:stg-deploy, applications, sync, stg/*, allow
    p, role:prd-deploy, applications, sync, prd/*, allow

    # Keycloak 그룹 → 역할
    g, deploy-dev, role:dev-deploy
    g, deploy-stg, role:stg-deploy
    g, deploy-prd, role:prd-deploy
    g, deploy-dev, role:viewer
    g, deploy-stg, role:viewer
    g, deploy-prd, role:viewer
```

> 이로써 **ArgoCD에서** "deploy-stg 그룹 유저는 stg Application만 sync 가능"이 강제됩니다. 이것이 권한의 최종 판단입니다.

### 3.6 GitLab SSO + 그룹 동기화

- GitLab을 Keycloak과 SSO 연동(OIDC 또는 SAML).
- Keycloak `groups`를 GitLab 그룹/역할에 매핑(Group Sync) → GitLab에서도 같은 그룹 기준으로 잡 실행을 게이트할 수 있게 함.

---

## 4. 핵심 구현 — "유저 RBAC에 따른 배포" 두 전략

### 전략 1 — ArgoCD가 권위 지점(유저 토큰 전파) 〔정밀/이상적〕

파이프라인이 **유저를 대표하는 토큰**으로 ArgoCD API를 호출 → ArgoCD가 그 유저의 Keycloak 그룹으로 RBAC 평가.

```mermaid
sequenceDiagram
    participant U as 유저(GitLab 로그인)
    participant P as GitLab 파이프라인(job)
    participant KC as Keycloak
    participant A as ArgoCD
    U->>P: deploy 잡 실행
    P->>P: GitLab ID 토큰 발급(triggering user 클레임 포함)
    P->>KC: 토큰 교환/JWT 그랜트 → argocd 오디언스 + 유저 groups
    KC-->>P: 유저 신원의 액세스 토큰
    P->>A: argocd app sync web-stg (유저 토큰)
    A->>A: groups 기반 policy.csv 평가 (deploy-stg?)
    A-->>P: 허용 시 stg 배포 / 아니면 403
```

구현 메모(현행 기능 상태):

- GitLab CI `id_tokens`로 **실행 유저 정보가 담긴 OIDC JWT**를 발급.
- 이를 Keycloak에서 **argocd 오디언스 + 유저 groups** 토큰으로 변환. 다만 <cite index="1-1">Keycloak 26.2부터 표준 토큰 교환(V2)이 OAuth 2.0 Token Exchange(RFC 8693)에 맞춰 정식 지원</cite>되지만, <cite index="6-1">표준 토큰 교환은 현재 내부 토큰→내부 토큰 교환으로 제한되며 아이덴티티 브로커링이나 주체 임퍼소네이션은 아직 다루지 않습니다.</cite> 외부 토큰(예: GitLab) 변환은 <cite index="4-1">레거시 토큰 교환(V1, preview·deprecated)</cite> 또는 <cite index="5-1">외부→내부 교환의 권장 대안인 JWT Authorization Grant(RFC 7523)</cite>로 처리해야 합니다.
- 즉 **가장 정밀하지만 외부 토큰 변환 부분이 고급/진화 중**입니다. 운영 도입 전 Keycloak 버전의 지원 범위를 확인하세요.

### 전략 2 — Keycloak 그룹 일원화(GitLab 잡 게이트 + ArgoCD RBAC) 〔실용/권장〕

**같은 Keycloak 그룹**이 GitLab의 "잡 실행 권한"과 ArgoCD의 "sync 권한"을 동시에 통제하게 합니다. GA 기능만으로 견고하게 구현됩니다.

- **GitLab 측**: Protected Environments로 `dev/stg/prd` 환경별 배포 잡을, Keycloak에서 동기화된 그룹(`deploy-dev/stg/prd`)에 속한 사용자만 실행 가능하도록 제한.
- **ArgoCD 측**: 같은 그룹이 `applications, sync, <env>/*`를 부여(3.5).
- 두 게이트가 **동일 그룹**에서 나오므로, 유저는 자신의 RBAC이 허용하는 클러스터로만 배포하게 됩니다.

```mermaid
flowchart LR
  u["유저 (Keycloak 그룹: deploy-stg)"] --> gl["GitLab: stg 배포 잡<br/>(Protected Env: deploy-stg만 실행)"]
  gl --> sync["ArgoCD sync 트리거 (web-stg)"]
  sync --> argo["ArgoCD RBAC: deploy-stg → stg/* sync 허용"]
  argo --> stg["stg 클러스터 배포"]
```

| 비교        | 전략 1 (유저 토큰 전파)      | 전략 2 (그룹 일원화)             |
| ----------- | ---------------------------- | -------------------------------- |
| 권한 판단   | ArgoCD가 유저 토큰으로 직접  | GitLab+ArgoCD 동일 그룹으로 이중 |
| 정밀성      | 요구에 가장 충실             | 동등한 효과(그룹이 단일 출처)    |
| 기능 의존   | 외부 토큰 교환(고급/진화 중) | **GA 기능만**                    |
| 운영 난이도 | 높음                         | 낮음(권장)                       |

> 권장: **전략 2를 기본**으로 하되(견고·단순), 더 엄격한 감사·임퍼소네이션 추적이 필요하면 전략 1을 부분 도입.

---

## 5. 파이프라인 deploy 잡 예시

```yaml
# .gitlab-ci.yml (배포 트리거 잡 — 환경별)
deploy-stg:
  stage: deploy
  environment: { name: stg } # Protected Environment로 deploy-stg 그룹만 실행 가능
  rules: [{ if: '$CI_COMMIT_BRANCH == "main"', when: manual }]
  id_tokens: # (전략 1) 유저 신원 담긴 OIDC 토큰
    ARGOCD_ID_TOKEN: { aud: argocd }
  script:
    # --- 전략 1: 유저 토큰으로 변환 후 sync ---
    - |
      USER_TOKEN=$(curl -s -X POST "$KC/realms/corp/protocol/openid-connect/token" \
        -d "grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer" \
        -d "client_id=ci-exchange" -d "client_secret=$CI_EXCHANGE_SECRET" \
        -d "assertion=$ARGOCD_ID_TOKEN" -d "audience=argocd" | jq -r .access_token)
      argocd app sync web-stg --server $ARGOCD_SERVER --auth-token "$USER_TOKEN"
    # --- 전략 2 대안: GitLab이 그룹으로 잡을 게이트했으므로
    #     서비스 토큰으로 sync해도 동일 경계 보장 ---
    # argocd app sync web-stg --server $ARGOCD_SERVER --auth-token "$ARGOCD_SVC_TOKEN"
```

> 전략 1은 `--auth-token`에 **유저 토큰**을 넣어 ArgoCD가 유저 RBAC을 평가(권한 없으면 403). 전략 2는 GitLab Protected Environment가 이미 그룹으로 게이트했으므로 sync 트리거가 곧 유저 권한 경계 내 동작입니다.

---

## 6. 보안·운영 권장

- **최소 권한**: prd `deploy-prd` 그룹은 최소 인원, 수동 승인(`when: manual`) + 승인자 분리.
- **클러스터 격리**: AppProject destination 제한으로 "잘못된 클러스터 배포"를 RBAC과 별개로 차단.
- **감사**: ArgoCD는 sync 주체를 기록 → 전략 1이면 유저 단위 감사 가능. GitLab도 잡 실행자 기록.
- **시크릿**: 클러스터 자격증명·토큰은 정기 회전, values 민감정보는 SOPS/ESO.
- **prd 분리 강화**: prd는 `targetRevision` 고정(태그) + 별도 MR 승인.

---

## 7. 요약

- **토폴로지**: common이 GitLab·Keycloak·ArgoCD를 호스팅, ArgoCD가 dev/stg/prd를 외부 클러스터로 관리. 클러스터 타깃은 **Application destination**으로 인코딩.
- **권한 모델**: Keycloak 그룹(`deploy-dev/stg/prd`) → ArgoCD RBAC(`applications, sync, <env>/*`). 이것이 "유저 RBAC에 따른 배포"의 최종 판단 지점.
- **구현 두 전략**: ① 유저 토큰을 ArgoCD까지 전파(정밀, 외부 토큰 교환 필요·고급) ② **Keycloak 그룹을 GitLab 잡 게이트와 ArgoCD RBAC에 공통 적용(GA 기능, 권장)**.
- **현행 주의**: Keycloak 표준 토큰 교환(26.2 GA)은 내부-내부 한정이라, 외부(GitLab) 토큰 변환은 JWT Authorization Grant 또는 레거시 교환을 검토.

> 한 줄 결론: 클러스터 타깃은 ArgoCD Application의 destination으로, 배포 권한은 Keycloak 그룹→ArgoCD RBAC으로 모델링하고, GitLab 파이프라인은 그 권한 경계 안에서 sync를 트리거하도록 구성합니다. 유저 신원을 ArgoCD까지 전파(전략 1)하면 가장 정밀하지만, 동일 Keycloak 그룹으로 GitLab과 ArgoCD를 함께 통제(전략 2)하는 것이 GA 기능만으로 견고하게 같은 결과를 냅니다.
