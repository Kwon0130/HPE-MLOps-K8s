# Keycloak 핵심 개념 · OIDC 연동 방법 · SSO 구성의 이유와 장점

> Keycloak의 구성 요소(realm, client, group 등)가 무엇인지, 다른 애플리케이션을 OIDC로 어떻게 연동하는지, 그리고 Keycloak으로 SSO를 구성하는 이유와 장점을 정리합니다.

---

## 1. Keycloak 핵심 개념

Keycloak은 오픈소스 **IAM(Identity and Access Management)** 솔루션으로, 인증(누구인가)과 인가(무엇을 할 수 있는가)를 중앙에서 담당합니다. 구성 요소는 다음과 같은 계층 구조를 가집니다.

```mermaid
flowchart TD
  KC["Keycloak 인스턴스"]
  KC --> M["master realm<br/>(관리 전용)"]
  KC --> R["corp realm<br/>(업무/서비스용)"]
  R --> CL["Clients<br/>(앱·서비스)"]
  R --> U["Users"]
  R --> G["Groups<br/>(계층형)"]
  R --> RO["Roles<br/>(realm / client)"]
  R --> CS["Client Scopes<br/>(+ Protocol Mappers)"]
  R --> IDP["Identity Providers<br/>(브로커링)"]
  R --> UF["User Federation<br/>(LDAP/AD)"]
```

텍스트 구조(렌더링 안 될 때):

```
Keycloak
├─ master realm        (Keycloak 자체 관리용 - 여기에 앱을 붙이지 않음)
└─ corp realm          (실제 서비스용 realm)
   ├─ Clients          애플리케이션/서비스
   ├─ Users            사용자
   ├─ Groups           사용자 묶음(계층형)
   ├─ Roles            권한 라벨(realm/client)
   ├─ Client Scopes    토큰 클레임 정의 + Protocol Mapper
   ├─ Identity Providers  외부 IdP 브로커링(Google, 타 OIDC/SAML)
   └─ User Federation  외부 사용자 저장소(LDAP/AD)
```

### 1.1 Realm — 격리 경계(테넌트)

**Realm은 사용자·자격증명·역할·그룹·클라이언트를 묶는 최상위 격리 단위**입니다. 서로 다른 realm은 완전히 분리됩니다.

- `master` realm: Keycloak **자체를 관리**하기 위한 특수 realm. 운영 애플리케이션을 여기에 붙이지 않습니다.
- 직접 만든 realm(예: `corp`): 실제 서비스/조직용. 이 안에 클라이언트와 사용자를 둡니다.
- 비유: realm = **하나의 조직/테넌트**. 멀티테넌시가 필요하면 realm을 분리합니다.

### 1.2 Client — 인증을 위임받는 애플리케이션

**Client는 Keycloak에 인증을 맡기는 애플리케이션/서비스**입니다. 유형은 크게 셋:

| 유형             | 시크릿          | 용도                                 | 예시                |
| ---------------- | --------------- | ------------------------------------ | ------------------- |
| **Confidential** | 있음            | 서버사이드 앱(시크릿 안전 보관 가능) | 백엔드 웹앱, ArgoCD |
| **Public**       | 없음(PKCE 사용) | SPA·모바일·CLI(시크릿 보관 불가)     | React SPA, CLI      |
| **Bearer-only**  | —               | 토큰 검증만 하는 리소스 서버         | API 서버            |

주요 설정: Client ID, 프로토콜(OIDC/SAML), **Valid Redirect URIs**, Web Origins, 활성 플로우(Authorization Code 등).

### 1.3 User — 로그인 주체

속성(attributes), 자격증명(credentials), 그룹/역할 매핑을 가지는 로그인 가능한 엔터티. 직접 생성하거나 **User Federation**으로 외부에서 가져옵니다.

### 1.4 Group — 사용자 묶음(계층형)

**여러 사용자를 묶는 단위**로, 계층(중첩) 구성이 가능합니다. 그룹에 역할·속성을 매핑하면 소속 사용자가 **상속**합니다. 조직도 표현, 권한 일괄 부여, 그리고 앞서 본 것처럼 **OIDC `groups` 클레임으로 앱 RBAC에 활용**하기 좋습니다.

### 1.5 Role — 권한 라벨

| 종류               | 범위             | 설명                          |
| ------------------ | ---------------- | ----------------------------- |
| **Realm role**     | realm 전역       | 모든 클라이언트에서 참조 가능 |
| **Client role**    | 특정 client 한정 | 그 앱 내부 권한               |
| **Composite role** | 묶음             | 여러 역할을 하나로 번들       |

역할은 사용자 또는 그룹에 부여합니다. (그룹 부여가 운영상 깔끔)

### 1.6 Client Scope & Protocol Mapper — 토큰에 무엇을 담을지

- **Client Scope**: 토큰에 넣을 클레임/역할의 **재사용 가능한 묶음**. default(항상)와 optional(요청 시)로 구분.
- **Protocol Mapper**: 사용자 속성·그룹·역할을 **토큰 클레임으로 변환**하는 규칙. 예: 그룹 멤버십을 `groups` 클레임으로, LDAP의 `mail`을 `email`로 매핑.

### 1.7 Identity Provider(브로커링) vs User Federation — 헷갈리기 쉬운 둘

| 구분      | Identity Provider(브로커링)  | User Federation                           |
| --------- | ---------------------------- | ----------------------------------------- |
| 개념      | **인증을 외부 IdP에 위임**   | **사용자 저장소를 외부와 연결**           |
| 대상      | Google, GitHub, 타 OIDC/SAML | LDAP, Active Directory, Kerberos          |
| 로그인 시 | 외부 IdP로 리다이렉트        | Keycloak이 외부 디렉터리에 직접 조회/bind |
| 예        | "Google로 로그인"            | 사내 LDAP 사용자 그대로 사용              |

### 1.8 그 외

- **Authentication Flow**: 로그인 단계(비밀번호, OTP/MFA, reCAPTCHA 등)를 조합·커스터마이즈.
- **Tokens(OIDC)**: ID Token(신원), Access Token(자원 접근), Refresh Token(갱신).
- **Sessions**: SSO 세션/클라이언트 세션 관리, **Single Logout**.

---

## 2. 다른 애플리케이션과 OIDC 연동 방법

### 2.1 OIDC 한 줄 요약

OIDC(OpenID Connect)는 **OAuth 2.0 위에 "신원(identity)" 계층을 얹은 표준**입니다. OAuth2가 "권한 위임(access token)"에 초점이라면, OIDC는 거기에 **ID Token**(사용자가 누구인지 담은 서명된 JWT)을 추가합니다.

### 2.2 공통 연동 절차 (어떤 앱이든 동일한 패턴)

1. **Keycloak에 Client 생성**: OIDC, Client ID 지정, 유형(confidential/public) 선택, **Valid Redirect URIs** 등록.
2. **Discovery 엔드포인트 확인**: 앱에 대부분 issuer만 주면 자동 검색됩니다.
   `https://keycloak.example.com/realms/corp/.well-known/openid-configuration`
3. **앱에 설정 주입**: issuer, client ID, (confidential이면) client secret, 요청 scope(`openid profile email groups` 등), redirect URI.
4. **필요한 클레임 매핑**: 그룹/역할이 필요하면 Client Scope·Protocol Mapper로 `groups`/`roles` 클레임 추가.
5. **앱이 토큰 검증·소비**: JWKS로 서명 검증 후 클레임을 읽어 **앱 자체 인가(RBAC)** 에 사용.

### 2.3 주요 OIDC 엔드포인트

| 용도          | 경로 (realm=corp 기준)                          |
| ------------- | ----------------------------------------------- |
| Discovery     | `/realms/corp/.well-known/openid-configuration` |
| Authorization | `/realms/corp/protocol/openid-connect/auth`     |
| Token         | `/realms/corp/protocol/openid-connect/token`    |
| UserInfo      | `/realms/corp/protocol/openid-connect/userinfo` |
| JWKS(서명키)  | `/realms/corp/protocol/openid-connect/certs`    |
| Logout        | `/realms/corp/protocol/openid-connect/logout`   |

### 2.4 Authorization Code Flow (가장 표준적인 흐름)

```mermaid
sequenceDiagram
    participant B as 브라우저/사용자
    participant App as 애플리케이션(Client)
    participant KC as Keycloak

    B->>App: 보호된 리소스 접근
    App->>B: Keycloak으로 리다이렉트 (authorization endpoint)
    B->>KC: 로그인 요청
    KC->>B: 로그인 폼 (필요 시 MFA)
    B->>KC: 자격증명 제출
    KC->>B: authorization code 발급 (redirect_uri로 리다이렉트)
    B->>App: code 전달
    App->>KC: code + client_secret → token 교환 (token endpoint)
    KC->>App: ID Token + Access Token (+ Refresh Token)
    App->>KC: (선택) JWKS로 서명 검증 / userinfo 조회
    App->>B: 세션 수립, 리소스 제공
```

> SPA·모바일·CLI 같은 **public client**는 시크릿을 안전히 보관할 수 없으므로 **PKCE**(code_verifier/challenge)를 사용해 같은 흐름을 안전하게 수행합니다.

### 2.5 앱이 OIDC를 직접 지원하지 않는 경우

ArgoCD·Grafana·Kibana·Harbor 등은 **네이티브 OIDC 설정**을 제공합니다(앞서 ArgoCD 예시처럼 issuer·clientID·clientSecret·scopes만 넣으면 됨). 반면 OIDC를 모르는 레거시 앱은 앞단에 **oauth2-proxy** 같은 인증 프록시를 두어, 프록시가 Keycloak과 OIDC를 처리하고 뒤의 앱에는 검증된 헤더만 전달하는 방식으로 연동합니다.

```
[사용자] → [oauth2-proxy (OIDC 처리)] → [레거시 앱 (인증 모름)]
                  │
                  └── Keycloak과 OIDC 핸드셰이크
```

---

## 3. Keycloak으로 SSO를 구성하는 이유와 장점

**SSO(Single Sign-On)** 는 한 번 로그인하면 연동된 여러 애플리케이션을 추가 로그인 없이 사용하는 방식입니다. 중앙 IdP(Keycloak)가 인증을 전담하고, 각 앱은 토큰으로 신원을 신뢰합니다.

### 3.1 핵심 이유 — "인증을 한 곳으로 모은다"

```
[SSO 없음]                          [SSO (Keycloak)]
앱A ── 자체 로그인/비번/MFA           앱A ─┐
앱B ── 자체 로그인/비번/MFA           앱B ─┼─► Keycloak(중앙 인증)
앱C ── 자체 로그인/비번/MFA           앱C ─┘   - 비번/MFA/정책 1곳
  → 계정 N개, 정책 제각각, 관리 지옥        → 계정 1개, 정책 일원화
```

### 3.2 장점 상세

| 분류                  | 장점                      | 설명                                                           |
| --------------------- | ------------------------- | -------------------------------------------------------------- |
| **사용자 경험**       | 단일 로그인               | 비밀번호 1개로 모든 앱 접근, 비밀번호 피로/재사용 감소         |
| **보안**              | 정책 일원화               | MFA·비밀번호 정책·brute-force 탐지를 **한 번에** 강제          |
| **보안**              | 앱이 비밀번호를 보지 않음 | 앱은 **토큰만** 받음 → 자격증명 유출면 축소, 단기 토큰         |
| **운영**              | 사용자 생명주기 중앙화    | 입·퇴사 처리 한 곳에서, 비활성화 시 **모든 앱 접근 즉시 차단** |
| **인가**              | 권한 데이터 전파          | 그룹/역할을 클레임으로 모든 앱에 일관 전달                     |
| **연동성**            | 표준 기반                 | OIDC/OAuth2/SAML → 광범위한 앱과 호환, 앱별 커스텀 인증 불필요 |
| **확장성**            | 페더레이션/브로커링       | 기존 LDAP/AD 재사용, Google/GitHub 소셜 로그인 추가 용이       |
| **개발 생산성**       | 인증 복잡성 위임          | 로그인·비번 재설정·MFA를 앱마다 만들 필요 없음                 |
| **감사/컴플라이언스** | 중앙 로그·정책            | 일관된 접근 로그·정책으로 SOC2/ISO 등 대응 용이                |
| **주권/비용**         | 오픈소스·셀프호스트       | 온프레미스·폐쇄망에서 자체 운영 가능, 벤더 종속 회피           |

### 3.3 보안 관점에서 특히 중요한 점

- **자격증명 노출면 축소**: 사용자의 비밀번호는 Keycloak만 알고, 앱은 서명된 토큰만 신뢰합니다.
- **즉시 회수(revocation)**: 퇴사자/탈취 계정을 Keycloak에서 비활성화하면 연동된 모든 앱의 접근이 끊깁니다(세션·토큰 만료/취소).
- **Single Logout**: 한 번의 로그아웃으로 여러 앱 세션을 종료할 수 있습니다.

### 3.4 트레이드오프(주의점)

SSO는 강력하지만 **Keycloak이 인증의 단일 지점**이 됩니다.

- **가용성**: Keycloak이 죽으면 모든 앱 로그인이 막힐 수 있음 → **HA 구성**(다중 인스턴스 + 외부 DB + 캐시) 필수.
- **보안 표적**: 중앙 인증이 곧 공격의 핵심 표적 → **하드닝**(관리 콘솔 접근 제한, 강력한 관리자 정책, 정기 업데이트).
- **초기 설계 비용**: realm/클라이언트/클레임/RBAC 설계에 초기 학습·설계 노력이 필요.

---

## 4. 요약

- **Realm**은 사용자·클라이언트·역할을 묶는 격리 경계(테넌트), **Client**는 인증을 위임받는 앱, **Group**은 사용자 묶음(역할 상속·클레임 활용), **Role**은 권한 라벨, **Client Scope/Protocol Mapper**는 토큰에 담을 클레임을 정의합니다. **User Federation**(LDAP 연결)과 **Identity Provider**(외부 IdP 위임)는 구분해서 이해해야 합니다.
- **OIDC 연동**은 어떤 앱이든 동일한 패턴 — ① Keycloak에 Client 생성 → ② issuer(discovery) 제공 → ③ clientID/secret/scope 설정 → ④ 필요한 클레임 매핑 → ⑤ 앱이 토큰 검증·소비. 표준 흐름은 Authorization Code(public은 PKCE)이며, OIDC를 모르는 앱은 oauth2-proxy로 감쌉니다.
- **SSO를 쓰는 이유**는 "인증을 한 곳으로 모아" 사용자 경험·보안·운영·컴플라이언스를 모두 개선하기 때문입니다. 대신 Keycloak이 단일 지점이 되므로 HA와 하드닝이 전제 조건입니다.

> 한 줄 결론: Keycloak은 **realm이라는 격리 경계 안에서 client(앱)들이 표준 OIDC로 인증을 위임받고, group/role을 클레임으로 받아 각자 인가를 수행**하게 해주는 중앙 인증 허브이며, 이를 통한 SSO는 분산된 인증을 일원화해 보안과 운영을 동시에 끌어올립니다.
