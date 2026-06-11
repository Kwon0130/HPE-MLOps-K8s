# Keycloak SSO 연동: OIDC vs SAML 비교

> Keycloak으로 SSO를 구성할 때 선택하는 두 프로토콜, **OIDC(OpenID Connect)** 와 **SAML 2.0** 을 비교합니다. Keycloak은 둘 다 IdP로서 완전히 지원하므로, 핵심은 "어떤 앱·환경에 무엇이 맞는가"입니다.

---

## 1. 두 프로토콜 한 줄 요약

|             | OIDC                           | SAML 2.0                |
| ----------- | ------------------------------ | ----------------------- |
| 세대        | 2014, 현대(클라우드 네이티브)  | 2005, 엔터프라이즈 표준 |
| 기반        | **OAuth 2.0** 위에 신원 계층   | 독립 표준               |
| 데이터 포맷 | **JSON / JWT**                 | **XML**                 |
| 토큰/메시지 | ID Token, Access Token (JWT)   | Assertion (서명된 XML)  |
| 주체 명칭   | OP(Provider=Keycloak) / RP(앱) | IdP(=Keycloak) / SP(앱) |

---

## 2. 인증 흐름 비교

### 2.1 OIDC — Authorization Code Flow

```mermaid
sequenceDiagram
    participant U as 사용자/브라우저
    participant App as 앱 (RP)
    participant KC as Keycloak (OP)

    U->>App: 보호된 리소스 접근
    App->>U: authorize 엔드포인트로 리다이렉트
    U->>KC: 로그인 (필요 시 MFA)
    KC->>U: authorization code 발급 (redirect_uri)
    U->>App: code 전달
    App->>KC: code + client_secret → 토큰 교환 (REST/JSON)
    KC->>App: ID Token + Access Token (JWT)
    App->>App: JWKS로 JWT 서명 검증
    App->>U: 세션 수립
```

### 2.2 SAML — Web Browser SSO (SP-initiated)

```mermaid
sequenceDiagram
    participant U as 사용자/브라우저
    participant SP as 앱 (SP)
    participant KC as Keycloak (IdP)

    U->>SP: 보호된 리소스 접근
    SP->>U: SAML AuthnRequest와 함께 IdP로 리다이렉트
    U->>KC: 로그인 (필요 시 MFA)
    KC->>U: SAML Response(서명된 Assertion) - HTTP-POST
    U->>SP: ACS로 Assertion POST
    SP->>SP: XML 서명 검증 + Assertion 파싱
    SP->>U: 세션 수립
```

> 공통점: 둘 다 **브라우저 리다이렉트** 기반의 웹 SSO입니다. 차이는 "무엇을 주고받느냐"(JWT vs 서명된 XML)와 "교환 방식"(REST 토큰 교환 vs 브라우저 POST)입니다.

---

## 3. 핵심 비교표

| 항목                | OIDC                                       | SAML 2.0                                 |
| ------------------- | ------------------------------------------ | ---------------------------------------- |
| 포맷                | JSON / JWT (경량)                          | XML (장황)                               |
| 기반 표준           | OAuth 2.0 + Identity 계층                  | 독립 SAML 표준                           |
| 토큰 전달           | REST 토큰 교환 (백채널)                    | 브라우저 POST/Redirect (프론트채널)      |
| 메타데이터 교환     | **Discovery 자동**(`.well-known`)          | **메타데이터 XML 수동** 교환             |
| 키/서명             | JWKS(JWT 서명)                             | XML-DSig(XML 정규화·서명)                |
| SPA/모바일/네이티브 | **강함** (PKCE 등)                         | 약함(브라우저 의존)                      |
| API/M2M             | **강함**(OAuth2 client credentials 등)     | 사실상 부적합                            |
| 마이크로서비스      | 적합(JWT 전파)                             | 부적합                                   |
| 로그아웃            | RP-initiated / front·back-channel          | SAML SLO                                 |
| 디버깅 난이도       | 낮음(JSON 가독성)                          | 높음(XML 정규화·네임스페이스)            |
| 보안 함정           | 토큰 검증·리다이렉트 처리                  | **XML Signature Wrapping 등 XML 취약점** |
| 생태계              | 현대 클라우드 네이티브(ArgoCD, Grafana 등) | 오래된 엔터프라이즈 앱/SaaS              |
| Keycloak 지원       | 완전 지원                                  | 완전 지원                                |

---

## 4. 차원별 상세

### 4.1 포맷과 경량성

- **OIDC**: JWT(JSON)는 컴팩트하고 가독성이 좋아 모바일·SPA·API에 적합하고 디버깅이 쉽습니다.
- **SAML**: XML Assertion은 표현력은 풍부하지만 장황하고, XML 정규화(canonicalization)·네임스페이스 때문에 처리·디버깅이 까다롭습니다.

### 4.2 메타데이터 교환

- **OIDC**: issuer 하나만 주면 `/.well-known/openid-configuration`에서 엔드포인트·키를 **자동 검색**. 설정이 간단합니다.
- **SAML**: IdP/SP가 서로 **메타데이터 XML**(엔티티 ID, ACS/SSO URL, 인증서)을 교환·등록해야 합니다. 수작업과 인증서 갱신 관리가 따릅니다.

### 4.3 클라이언트 유형 적합성

- **OIDC**: 웹·**SPA·모바일·CLI·API·마이크로서비스** 전반. public client는 PKCE로 안전하게. M2M은 OAuth2 client credentials.
- **SAML**: 본질적으로 **브라우저 기반 웹 SSO**에 특화. 네이티브/모바일/API에는 부적합합니다.

### 4.4 보안 관점

- **OIDC**: 서명된 JWT를 JWKS로 검증. 주의점은 토큰 검증 정확성, redirect_uri 화이트리스트, PKCE 사용 등.
- **SAML**: XML 서명 검증이 핵심인데, **XML Signature Wrapping(XSW)** 같은 XML 고유 공격이 있어 라이브러리 구현 품질이 중요합니다.

### 4.5 로그아웃

- **OIDC**: RP-initiated logout, front-channel/back-channel logout 지원.
- **SAML**: SAML Single Logout(SLO)을 지원하나, 다수 SP 간 SLO는 구현·호환성 이슈가 잦습니다.

---

## 5. Keycloak에서의 실제 차이

- **Client 생성 시 프로토콜 선택**: Keycloak에서 Client를 만들 때 `OpenID Connect` 또는 `SAML`을 고릅니다. Keycloak이 OP/IdP 역할을 모두 수행합니다.
- **클레임/속성 매핑**:
  - OIDC → **Protocol Mapper**로 `groups`, `roles` 등을 JWT 클레임에 주입.
  - SAML → **SAML Attribute Mapper**로 속성을 Assertion에 주입.
- **브로커링(업스트림)**: Keycloak의 Identity Provider로 **OIDC형/SAML형 둘 다** 추가 가능(예: Okta를 OIDC 또는 SAML로 브로커링).
- **앞서 다룬 ArgoCD/Grafana 류**는 모두 **OIDC 네이티브** 연동이 표준 경로입니다.

---

## 6. 언제 무엇을 쓰나

### OIDC를 선택

- **신규(greenfield) 앱**, 클라우드 네이티브 도구(ArgoCD, Grafana, Kibana, Harbor 등)
- SPA·모바일·CLI·API·마이크로서비스
- 단순한 설정·디버깅, 표준 RBAC 클레임(`groups`) 활용

### SAML을 선택

- 앱이 **SAML만 지원**하는 경우(레거시 엔터프라이즈 앱, 일부 오래된 SaaS)
- 조직 표준/규제가 SAML을 요구하는 경우
- 이미 SAML 메타데이터 기반 연동 자산이 갖춰진 환경

> 원칙: **선택권이 있으면 OIDC**, **앱이 SAML만 말하면 SAML**. Keycloak은 둘을 동시에 운영할 수 있으므로, 신규는 OIDC로 가고 레거시만 SAML로 붙이는 혼합 운영이 일반적입니다.

---

## 7. 요약

- **OIDC**: JSON/JWT 기반의 현대 표준. OAuth2 위에 신원 계층을 얹어 **SPA·모바일·API·마이크로서비스**까지 폭넓게 적합하고, Discovery로 설정이 간단하며 디버깅이 쉽습니다.
- **SAML**: XML 기반의 성숙한 엔터프라이즈 표준. **브라우저 기반 웹 SSO**에 강하고 레거시 앱 호환성이 좋지만, 장황한 XML·메타데이터 수작업·XML 고유 보안 함정이 부담입니다.
- **Keycloak**은 둘 다 완전 지원하므로, **신규 앱은 OIDC를 기본으로, SAML만 지원하는 앱은 SAML로** 붙이는 것이 합리적입니다.

> 한 줄 결론: 현대적 유연성과 단순함이 필요하면 OIDC, 레거시 호환성이나 SAML 강제 요건이 있으면 SAML. 대부분의 신규 온프레미스 플랫폼 구성에서는 OIDC가 기본 선택입니다.
