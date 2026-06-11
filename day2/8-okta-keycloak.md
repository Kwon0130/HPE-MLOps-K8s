# 고객사가 Okta를 이미 쓰는 경우: On-Prem SSO 연동 방식 비교

> 두 가지 접근을 비교합니다.
> **방식 A** — 온프레미스 앱을 **Okta에 직접** SSO 연동
> **방식 B** — Okta를 **Keycloak에 브로커링**하고, 온프레미스 앱은 **Keycloak에** SSO 연동

---

## 1. 두 아키텍처 한눈에 보기

### 방식 A — On-Prem 앱 ↔ Okta 직접 연동

```mermaid
flowchart LR
  subgraph OnPrem["On-Prem 환경"]
    a1["App A (OIDC)"]
    a2["App B (SAML)"]
    a3["App C (OIDC 미지원<br/>→ proxy 필요)"]
  end
  subgraph Cloud["Cloud"]
    okta["Okta (IdP)<br/>사용자 · MFA · 정책"]
  end
  a1 -->|OIDC| okta
  a2 -->|SAML| okta
  a3 -->|proxy 경유| okta
```

각 온프레미스 앱이 **Okta의 Application으로 직접 등록**되고, 인증·MFA·정책·사용자 저장소를 모두 Okta(클라우드)가 처리합니다.

### 방식 B — On-Prem 앱 ↔ Keycloak ↔ Okta(브로커링)

```mermaid
flowchart LR
  subgraph OnPrem["On-Prem 환경"]
    a1["App A"]
    a2["App B"]
    a3["App C"]
    kc["Keycloak (Broker IdP)<br/>로컬 Client · RBAC · 클레임 매핑"]
    local["로컬 사용자 / 서비스계정<br/>(선택: LDAP federation)"]
  end
  subgraph Cloud["Cloud"]
    okta["Okta (Upstream IdP)"]
  end
  a1 --> kc
  a2 --> kc
  a3 --> kc
  kc -->|"Identity Brokering (OIDC/SAML)"| okta
  kc --- local
```

온프레미스에 **Keycloak을 중개 IdP로** 두고, Okta를 Keycloak의 **Identity Provider(upstream)** 로 등록합니다. 앱은 로컬 Keycloak만 바라보고, 실제 사용자 인증만 Okta로 위임됩니다.

텍스트 비교:

```
방식 A:  [On-Prem 앱들] ───────────────► [Okta(Cloud)]
                (각 앱이 Okta에 직접 등록)

방식 B:  [On-Prem 앱들] ──► [Keycloak(On-Prem)] ──브로커링──► [Okta(Cloud)]
                (앱은 Keycloak만 신뢰)        (인증만 위임)
```

---

## 2. 브로커링 로그인 흐름 (방식 B)

```mermaid
sequenceDiagram
    participant U as 사용자
    participant App as On-Prem 앱
    participant KC as Keycloak (Broker)
    participant OK as Okta (Upstream)

    U->>App: 접근
    App->>KC: OIDC 인증 요청 (로컬)
    KC->>OK: 브로커링 → Okta로 리다이렉트
    OK->>U: Okta 로그인 + MFA
    U->>OK: 자격증명/MFA
    OK->>KC: 인증 결과(토큰/Assertion)
    KC->>KC: First-login 매핑 · 클레임 정규화 · 로컬 RBAC
    KC->>App: Keycloak ID/Access Token 발급
    App->>U: 세션 수립
```

핵심: 앱은 **Keycloak이 발급한 토큰**만 신뢰하며, 업스트림이 Okta든 무엇이든 신경 쓰지 않습니다. Keycloak이 일종의 **인증 추상화 계층**이 됩니다.

---

## 3. 핵심 비교표

| 항목                            | 방식 A (Okta 직접)            | 방식 B (Keycloak 브로커링)                            |
| ------------------------------- | ----------------------------- | ----------------------------------------------------- |
| 구성 요소                       | 앱 + Okta                     | 앱 + **Keycloak** + Okta                              |
| 앱이 신뢰하는 IdP               | Okta                          | **Keycloak** (Okta는 뒤에 숨음)                       |
| 네트워크 의존                   | 앱→클라우드 직접 의존         | 앱→로컬 Keycloak (클라우드 hop은 Keycloak/브라우저가) |
| 앱 통합 관리 주체               | **고객사 Okta 관리자**        | **온프레미스 팀**(로컬에서 자유롭게)                  |
| 클레임/RBAC 매핑                | Okta 그룹/클레임에 종속       | Keycloak에서 **정규화·재매핑** 가능                   |
| 업스트림 IdP 교체               | 앱마다 재설정 필요            | **Keycloak 한 곳만** 바꾸면 됨(앱 무영향)             |
| 로컬 전용 ID(서비스계정/협력사) | 어려움(모두 Okta에)           | **Keycloak에 로컬 생성/federation 가능**              |
| 비-OIDC/레거시 앱               | 앱마다 proxy 필요             | Keycloak이 흡수 + 필요 시 proxy                       |
| 운영 부담                       | 낮음(추가 컴포넌트 없음)      | **높음**(Keycloak HA·패치·하드닝)                     |
| 첫 로그인 지연                  | 1-hop                         | 2-hop(이후 Keycloak 세션으로 SSO)                     |
| 공격 표면                       | Okta(외부 신뢰)               | Keycloak(내부) + Okta                                 |
| 라이선스/비용                   | Okta 앱/사용자 단위 비용 가능 | Keycloak 오픈소스(운영 인건비 발생)                   |
| 클라우드 장애/폐쇄망            | 로그인 전면 중단·불가         | **부분적 자립 가능**(로컬 ID·기존 세션)               |
| 거버넌스 경계                   | 고객사 IT가 전권              | 온프레미스 팀이 로컬 통제권 확보                      |

---

## 4. 차원별 상세 비교

### 4.1 통제권과 조직 경계 (가장 현실적인 차이)

- **방식 A**: 모든 앱 통합이 **고객사 Okta 테넌트**에 등록되어야 합니다. 즉 새 앱을 붙이거나 클레임을 바꾸거나 RBAC을 조정할 때마다 **고객사 IT/보안팀의 협조·승인**이 필요합니다. 온프레미스 운영팀의 자율성이 제한됩니다.
- **방식 B**: 앱 통합·클라이언트 생성·클레임 매핑·RBAC을 **온프레미스 Keycloak에서 자체 수행**합니다. 고객사 Okta에는 "Keycloak 하나"만 등록하면 되어, 양 조직의 책임이 **깔끔히 분리**됩니다. 이 점이 실무에서 방식 B를 택하는 가장 큰 이유인 경우가 많습니다.

### 4.2 결합도와 IdP 교체 (vendor lock-in)

- **방식 A**: 앱이 Okta에 직접 결합 → 나중에 IdP를 Azure Entra ID 등으로 바꾸면 **모든 앱을 재설정**해야 합니다.
- **방식 B**: 앱은 Keycloak에만 결합 → 업스트림을 Okta에서 다른 IdP로 바꿔도 **Keycloak의 Identity Provider 설정만 교체**하면 됩니다. 앱은 영향받지 않습니다. (멀티 IdP 동시 운영도 가능)

### 4.3 클레임 정규화와 RBAC

- **방식 A**: 앱이 받는 클레임은 **Okta의 형식·그룹 구조**에 종속됩니다. 앱마다 Okta 그룹을 맞춰야 합니다.
- **방식 B**: Keycloak이 Okta에서 온 정보를 받아 **자체 그룹/역할로 정규화**한 뒤 일관된 클레임을 모든 앱에 발급합니다. 앞서 다룬 ArgoCD `groups` 클레임 같은 RBAC을 **업스트림과 무관하게** 표준화할 수 있습니다.

### 4.4 로컬 전용 아이덴티티 (온프레미스의 현실)

온프레미스에는 Okta에 없는 정체성이 흔합니다 — 서비스 계정, 머신 아이덴티티, 단기 협력사, 운영 도구용 계정 등.

- **방식 A**: 이들을 모두 Okta에 만들어야 해서 부자연스럽고 라이선스 부담이 생깁니다.
- **방식 B**: Keycloak에 **로컬 사용자/서비스 계정을 직접 생성**하거나 사내 LDAP을 federation하여, **Okta 사용자 + 로컬 사용자를 하나의 IdP로 통합**할 수 있습니다.

### 4.5 가용성·폐쇄망 내성

- **방식 A**: Okta(클라우드)가 도달 불가하면 **모든 로그인 중단**. 완전 폐쇄망(air-gap)에서는 **사용 불가**.
- **방식 B**: 브로커링 로그인 자체는 여전히 Okta 도달이 필요하지만, **기존 Keycloak 세션은 유지**되고, **로컬 사용자/federation 경로는 클라우드 없이도 동작**합니다. 폐쇄망에서 더 우아하게 degrade됩니다.

### 4.6 운영 부담·보안 표면 (방식 B의 비용)

- 방식 B는 **Keycloak이라는 운영 대상**이 추가됩니다 → HA(다중 인스턴스 + 외부 DB + 캐시), 패치, 백업, 하드닝이 필요.
- Keycloak이 인증의 단일 지점이 되므로 죽으면 광범위한 영향 → **이중화 필수**.
- 반면 방식 A는 추가 컴포넌트가 없어 운영이 단순합니다(대신 통제권·자립성을 포기).

---

## 5. 언제 어느 쪽을 택하나

### 방식 A (Okta 직접)가 적합한 경우

- 온프레미스 앱이 **소수**이고 모두 OIDC/SAML을 잘 지원
- 고객사 IT가 앱 통합까지 **책임지고 관리**하기로 합의됨
- 추가 컴포넌트 운영 여력이 없고, **단순함**이 최우선
- 폐쇄망 요구가 없고 클라우드 상시 연결이 보장됨

### 방식 B (Keycloak 브로커링)가 적합한 경우

- 온프레미스에 **앱이 많고**, 통합/클레임/RBAC을 **자체 통제**하고 싶음
- **로컬 전용 아이덴티티**(서비스 계정·협력사·머신)가 존재
- 향후 **IdP 교체·멀티 IdP** 가능성, 벤더 종속 회피가 중요
- **폐쇄망/부분 자립**이나 클라우드 장애 내성이 필요
- 앞서 구성한 **ArgoCD 등과의 표준화된 RBAC**을 업스트림과 분리해 운영하고 싶음

---

## 6. 요약

- **방식 A**는 "앱을 Okta에 직접 꽂는" 단순한 구조로, 운영 부담이 적은 대신 **통제권이 고객사 Okta에 집중**되고 폐쇄망·로컬 ID·IdP 교체에 약합니다.
- **방식 B**는 Keycloak을 **온프레미스 인증 추상화 계층**으로 두어, 앱 통합·RBAC·로컬 ID를 자체 통제하고 IdP 교체·폐쇄망 내성을 확보합니다. 대신 **Keycloak 운영(HA·하드닝) 비용**을 떠안습니다.

> 한 줄 결론: 앱이 적고 단순함이 최우선이면 **A**, 온프레미스 자율성·로컬 아이덴티티·IdP 독립성·폐쇄망 내성이 필요하면 **B**. 실무에서는 "고객사 Okta는 그대로 두되, 온프레미스 쪽 통제권과 표준 RBAC을 확보"하려는 목적에서 **B(Keycloak 브로커링)** 를 채택하는 경우가 많습니다.
