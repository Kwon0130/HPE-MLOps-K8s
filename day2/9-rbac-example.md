# Keycloak(LDAP 연동) ↔ ArgoCD OIDC 연동 + 프로젝트별 RBAC 구성 가이드

> 목표: LDAP의 3개 사용자(`user-web`, `user-was`, `user-db`)를 Keycloak으로 페더레이션하고, Keycloak ↔ ArgoCD를 OIDC로 연동한 뒤, ArgoCD의 3개 프로젝트(`web`, `was`, `db`)에 대해 사용자별로 정확한 read/write 권한을 부여합니다.
>
> ⚠️ **해석 가정**: 요구사항의 "user-web은 *user-web 프로젝트*를 read/write"는 프로젝트 목록(web/was/db)에 맞춰 **`web` 프로젝트**를 의미하는 것으로 해석했습니다.

---

## 1. 권한 매트릭스 (요구사항 정리)

| 사용자(LDAP) | `web` 프로젝트 | `was` 프로젝트 | `db` 프로젝트 |
| ------------ | :------------: | :------------: | :-----------: |
| **user-web** |  read + write  |      read      | — (권한 없음) |
| **user-was** |  read + write  |  read + write  |     read      |
| **user-db**  | — (권한 없음)  | — (권한 없음)  | read + write  |

- **read** = ArgoCD `applications, get` (애플리케이션 조회)
- **write** = `create / update / delete / sync / override / action/*` (생성·수정·삭제·동기화 등)

---

## 2. 전체 아키텍처

```mermaid
flowchart LR
  subgraph LDAP["LDAP 디렉터리"]
    u1["user-web"]
    u2["user-was"]
    u3["user-db"]
  end

  subgraph KC["Keycloak (realm: corp)"]
    fed["User Federation<br/>(LDAP Provider)"]
    g1["group: argocd-web"]
    g2["group: argocd-was"]
    g3["group: argocd-db"]
    cl["OIDC Client: argocd<br/>+ groups mapper"]
  end

  subgraph AC["ArgoCD"]
    oidc["argocd-cm<br/>(oidc.config)"]
    rbac["argocd-rbac-cm<br/>(policy.csv)"]
    pweb["project: web"]
    pwas["project: was"]
    pdb["project: db"]
  end

  u1 --> fed
  u2 --> fed
  u3 --> fed
  fed --> g1
  fed --> g2
  fed --> g3
  g1 --> cl
  g2 --> cl
  g3 --> cl
  cl -->|"ID Token (groups 클레임)"| oidc
  oidc --> rbac
  rbac --> pweb
  rbac --> pwas
  rbac --> pdb
```

텍스트 다이어그램(렌더링 안 될 때 참고):

```
[LDAP]                  [Keycloak: realm corp]                 [ArgoCD]
user-web ─┐
user-was ─┼─► User Federation ─► groups ─► OIDC Client ─► argocd-cm(OIDC)
user-db  ─┘     (LDAP)          argocd-web    argocd       │  + groups claim
                                argocd-was               argocd-rbac-cm
                                argocd-db                 (policy.csv)
                                                              │
                                                   ┌──────────┼──────────┐
                                                 web        was         db   (projects)
```

### 설계 핵심 — "사용자 → 그룹 → 역할 → 프로젝트"

직접 사용자에 권한을 박지 않고 **그룹(Keycloak) → 역할(ArgoCD role) → 프로젝트** 로 연결합니다. 이렇게 하면 LDAP/Keycloak 쪽은 "누가 어떤 그룹인가"만, ArgoCD 쪽은 "그룹이 무엇을 할 수 있는가"만 관리하면 되어 책임이 깔끔하게 분리됩니다.

| LDAP 사용자 | Keycloak 그룹 | ArgoCD 역할(roles)                         |
| ----------- | ------------- | ------------------------------------------ |
| user-web    | `argocd-web`  | `role:web-rw`, `role:was-ro`               |
| user-was    | `argocd-was`  | `role:web-rw`, `role:was-rw`, `role:db-ro` |
| user-db     | `argocd-db`   | `role:db-rw`                               |

---

## 3. 사전 가정(환경)

| 항목                | 예시 값                          |
| ------------------- | -------------------------------- |
| Keycloak URL        | `https://keycloak.example.com`   |
| Keycloak realm      | `corp`                           |
| ArgoCD URL          | `https://argocd.example.com`     |
| ArgoCD 네임스페이스 | `argocd`                         |
| ArgoCD 프로젝트     | `web`, `was`, `db` (이미 생성됨) |

---

## 4. Keycloak 설정

### 4.1 LDAP User Federation 구성

Keycloak Admin Console → 해당 realm(`corp`) → **User Federation** → **Add LDAP provider**.

| 설정                    | 값(예시)                              | 설명           |
| ----------------------- | ------------------------------------- | -------------- |
| Vendor                  | `Other` / `Active Directory` 등       | LDAP 벤더      |
| Connection URL          | `ldap://ldap.example.com:389`         | LDAP 서버      |
| Bind type               | `simple`                              |                |
| Bind DN                 | `cn=admin,dc=example,dc=com`          | 조회용 계정    |
| Bind credentials        | (비밀번호)                            |                |
| Users DN                | `ou=users,dc=example,dc=com`          | 사용자 OU      |
| Username LDAP attribute | `uid` (또는 `sAMAccountName`)         | 로그인 ID 매핑 |
| RDN LDAP attribute      | `uid`                                 |                |
| UUID LDAP attribute     | `entryUUID` (AD면 `objectGUID`)       |                |
| User Object Classes     | `inetOrgPerson, organizationalPerson` |                |

저장 후 **Synchronize all users** 로 `user-web`, `user-was`, `user-db`를 가져옵니다. (Users 메뉴에서 3명이 보이면 성공)

### 4.2 그룹 생성 및 사용자 배정

LDAP에는 사용자만 있으므로, **그룹은 Keycloak에서 생성**합니다.

realm → **Groups** → 다음 3개 그룹 생성:

- `argocd-web`
- `argocd-was`
- `argocd-db`

그런 다음 각 사용자(Users → 해당 사용자 → **Groups** 탭 → Join)를 배정:

```
user-web  ──► argocd-web
user-was  ──► argocd-was
user-db   ──► argocd-db
```

> (대안) LDAP에 그룹이 존재한다면 User Federation에 **group-ldap-mapper** 를 추가해 자동 동기화할 수 있으나, 본 시나리오는 LDAP에 사용자만 있으므로 Keycloak에서 직접 생성합니다.

### 4.3 ArgoCD용 OIDC 클라이언트 생성

realm → **Clients** → **Create client**.

| 설정                  | 값                                                                                            |
| --------------------- | --------------------------------------------------------------------------------------------- |
| Client type           | `OpenID Connect`                                                                              |
| Client ID             | `argocd`                                                                                      |
| Client authentication | **On** (confidential)                                                                         |
| Standard flow         | **On** (Authorization Code)                                                                   |
| Valid redirect URIs   | `https://argocd.example.com/auth/callback` 그리고 CLI용 `http://localhost:8085/auth/callback` |
| Web origins           | `https://argocd.example.com`                                                                  |

생성 후 **Credentials** 탭에서 **Client secret** 값을 복사해 둡니다(ArgoCD에서 사용).

### 4.4 groups 클레임 매퍼 추가 (가장 중요)

ArgoCD가 RBAC을 판단하려면 OIDC 토큰에 `groups` 클레임이 들어가야 합니다.

Clients → `argocd` → **Client scopes** → `argocd-dedicated` → **Add mapper** → **By configuration** → **Group Membership**.

| 설정                | 값       | 의미                                               |
| ------------------- | -------- | -------------------------------------------------- |
| Name                | `groups` |                                                    |
| Token Claim Name    | `groups` | 토큰에 들어갈 클레임 이름                          |
| **Full group path** | **OFF**  | OFF면 클레임이 `argocd-web` (ON이면 `/argocd-web`) |
| Add to ID token     | ON       |                                                    |
| Add to access token | ON       |                                                    |
| Add to userinfo     | ON       |                                                    |

> ⚠️ **흔한 함정**: Full group path를 ON으로 두면 클레임 값이 `/argocd-web`처럼 슬래시가 붙습니다. 그 경우 뒤의 ArgoCD `policy.csv`에서도 `/argocd-web`로 맞춰야 합니다. 본 가이드는 **OFF** 기준으로 작성합니다.

---

## 5. ArgoCD 설정

### 5.1 클라이언트 시크릿 저장 (argocd-secret)

```bash
kubectl -n argocd patch secret argocd-secret \
  --patch="{\"stringData\": {\"oidc.keycloak.clientSecret\": \"<KEYCLOAK_CLIENT_SECRET>\"}}"
```

### 5.2 OIDC 설정 (argocd-cm)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.example.com
  oidc.config: |
    name: Keycloak
    issuer: https://keycloak.example.com/realms/corp
    clientID: argocd
    clientSecret: $oidc.keycloak.clientSecret   # argocd-secret의 키를 참조
    requestedScopes:
      - openid
      - profile
      - email
      - groups
    requestedIDTokenClaims:
      groups:
        essential: true
```

> 참고: Keycloak 17 미만(WildFly 기반)에서는 issuer 경로가 `https://keycloak.example.com/auth/realms/corp`처럼 `/auth`가 붙습니다. 최신 Quarkus 기반은 `/auth`가 없습니다.

### 5.3 RBAC 설정 (argocd-rbac-cm) — 핵심

아래 `policy.csv`가 권한 매트릭스를 그대로 구현합니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  # groups 클레임을 RBAC 주체로 사용
  scopes: "[groups]"
  # 명시적으로 부여되지 않은 모든 권한은 거부 (deny by default)
  policy.default: ""
  policy.csv: |
    ###########################################################
    # 1) 프로젝트별 READ-ONLY 역할 (read = get)
    ###########################################################
    p, role:web-ro, applications, get, web/*, allow
    p, role:web-ro, projects, get, web, allow

    p, role:was-ro, applications, get, was/*, allow
    p, role:was-ro, projects, get, was, allow

    p, role:db-ro, applications, get, db/*, allow
    p, role:db-ro, projects, get, db, allow

    ###########################################################
    # 2) 프로젝트별 READ-WRITE 역할 (read 포함 + write 액션)
    ###########################################################
    # web read-write
    p, role:web-rw, applications, get, web/*, allow
    p, role:web-rw, applications, create, web/*, allow
    p, role:web-rw, applications, update, web/*, allow
    p, role:web-rw, applications, delete, web/*, allow
    p, role:web-rw, applications, sync, web/*, allow
    p, role:web-rw, applications, override, web/*, allow
    p, role:web-rw, applications, action/*, web/*, allow
    p, role:web-rw, projects, get, web, allow

    # was read-write
    p, role:was-rw, applications, get, was/*, allow
    p, role:was-rw, applications, create, was/*, allow
    p, role:was-rw, applications, update, was/*, allow
    p, role:was-rw, applications, delete, was/*, allow
    p, role:was-rw, applications, sync, was/*, allow
    p, role:was-rw, applications, override, was/*, allow
    p, role:was-rw, applications, action/*, was/*, allow
    p, role:was-rw, projects, get, was, allow

    # db read-write
    p, role:db-rw, applications, get, db/*, allow
    p, role:db-rw, applications, create, db/*, allow
    p, role:db-rw, applications, update, db/*, allow
    p, role:db-rw, applications, delete, db/*, allow
    p, role:db-rw, applications, sync, db/*, allow
    p, role:db-rw, applications, override, db/*, allow
    p, role:db-rw, applications, action/*, db/*, allow
    p, role:db-rw, projects, get, db, allow

    ###########################################################
    # 3) 그룹 → 역할 바인딩 (권한 매트릭스 구현)
    ###########################################################
    # user-web: web(rw) + was(ro)
    g, argocd-web, role:web-rw
    g, argocd-web, role:was-ro

    # user-was: web(rw) + was(rw) + db(ro)
    g, argocd-was, role:web-rw
    g, argocd-was, role:was-rw
    g, argocd-was, role:db-ro

    # user-db: db(rw)
    g, argocd-db, role:db-rw
```

### 5.4 적용

```bash
kubectl apply -f argocd-cm.yaml -f argocd-rbac-cm.yaml

# 변경 반영 (재시작)
kubectl -n argocd rollout restart deploy argocd-server
```

---

## 6. 인증·인가 동작 흐름

```mermaid
sequenceDiagram
    participant U as user-web
    participant A as ArgoCD (argocd-server)
    participant K as Keycloak (realm corp)
    participant L as LDAP

    U->>A: SSO 로그인 클릭
    A->>K: OIDC 인증 요청 (Authorization Code, redirect)
    K->>L: 자격증명 검증 (LDAP bind)
    L-->>K: 인증 성공 + 사용자 속성
    K-->>A: ID Token 발급 (groups: ["argocd-web"])
    A->>A: scopes=[groups] → policy.csv 평가<br/>argocd-web → role:web-rw, role:was-ro
    A-->>U: web=read/write, was=read 권한으로 UI 표시
```

흐름 요약: **LDAP에서 비밀번호 검증 → Keycloak이 groups 클레임 포함 토큰 발급 → ArgoCD가 groups로 policy.csv를 평가 → 프로젝트별 권한 부여.**

---

## 7. 검증 방법

### 7.1 토큰에 groups가 들어오는지 확인

- ArgoCD UI 로그인 → 우측 상단 **User Info** 에서 groups 확인, 또는
- `argocd account get-user-info` (OIDC 로그인 후)로 groups 클레임 확인.

### 7.2 사용자별 기대 결과

| 동작               | user-web | user-was | user-db |
| ------------------ | :------: | :------: | :-----: |
| `web` 앱 조회      |    ✅    |    ✅    |   ❌    |
| `web` 앱 sync/수정 |    ✅    |    ✅    |   ❌    |
| `was` 앱 조회      |    ✅    |    ✅    |   ❌    |
| `was` 앱 sync/수정 |    ❌    |    ✅    |   ❌    |
| `db` 앱 조회       |    ❌    |    ✅    |   ✅    |
| `db` 앱 sync/수정  |    ❌    |    ❌    |   ✅    |

### 7.3 CLI로 권한 시뮬레이션

```bash
# 특정 주체가 특정 동작을 할 수 있는지 검사
argocd admin settings rbac can argocd-web sync applications "web/my-app" \
  --policy-file policy.csv          # → yes

argocd admin settings rbac can argocd-web sync applications "was/my-app" \
  --policy-file policy.csv          # → no (was는 read-only)

argocd admin settings rbac can argocd-db get applications "web/my-app" \
  --policy-file policy.csv          # → no
```

---

## 8. 트러블슈팅 / 주의사항

| 증상                                | 원인·해결                                                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 로그인은 되는데 모든 게 보이지 않음 | groups 클레임 누락. Keycloak 매퍼(`groups`)가 ID/Access token에 추가됐는지, `requestedScopes`에 `groups` 포함됐는지 확인 |
| 권한이 의도와 다름                  | `policy.csv`의 그룹명이 토큰 클레임과 일치하는지 확인. **Full group path ON이면 `/argocd-web`** 로 작성 필요             |
| `web/*` 객체 매칭 안 됨             | 애플리케이션이 실제로 해당 AppProject(`web`)에 속해 있는지 확인 (`spec.project: web`)                                    |
| issuer 불일치                       | Keycloak 버전별 `/auth` 경로 차이 확인                                                                                   |
| 변경이 반영 안 됨                   | `argocd-server` 재시작                                                                                                   |

> 보안 강화 팁: `policy.default: ''`(빈 값)로 두어 명시되지 않은 권한은 모두 거부합니다. 또한 ArgoCD AppProject 자체에서도 `sourceRepos`, `destinations`, `roles` 등으로 프로젝트 경계를 강제하면 RBAC과 이중으로 격리됩니다.

---

## 9. 요약

- **연동 구조**: LDAP(사용자) → Keycloak(User Federation + 그룹 + OIDC 클라이언트 + groups 매퍼) → ArgoCD(argocd-cm OIDC + argocd-rbac-cm RBAC).
- **권한 모델**: 사용자→그룹(Keycloak)→역할(ArgoCD role)→프로젝트. 그룹 3개(`argocd-web/was/db`)에 read-only/read-write 역할을 조합해 매트릭스를 정확히 구현.
- **핵심 포인트 3가지**: ① Keycloak groups 매퍼로 토큰에 `groups` 주입(Full group path 설정 주의), ② argocd-cm `requestedScopes`에 `groups` 포함, ③ argocd-rbac-cm `scopes: '[groups]'` + 프로젝트 스코프 `applications, <action>, <project>/*` 정책.
- **결과**: user-web=web(rw)/was(ro), user-was=web(rw)/was(rw)/db(ro), user-db=db(rw).
