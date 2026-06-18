# MetalLB + NGINX Gateway Fabric

> 베어메탈/온프레미스 Kubernetes에서 외부 트래픽을 받아 서비스로 라우팅하는 현대적 구성을, **L3/L4 계층(MetalLB)** 과 **L7 게이트웨이 계층(NGINX Gateway Fabric)** 의 역할 분담 관점에서 정리합니다.

---

## 1. 큰 그림 — 두 계층의 역할 분담

베어메탈 클러스터에서 "외부 사용자 → 파드"까지 트래픽이 닿으려면 서로 다른 두 문제를 풀어야 합니다.

| 문제                          | 질문                                                        | 해결 컴포넌트            | 계층                     |
| ----------------------------- | ----------------------------------------------------------- | ------------------------ | ------------------------ |
| ① 외부에서 닿을 IP 확보       | "`type: LoadBalancer` 서비스에 줄 외부 IP를 누가 할당하나?" | **MetalLB**              | L2/L3 (IP·ARP·BGP)       |
| ② 요청을 어디로 보낼지 라우팅 | "어떤 호스트/경로 요청을 어느 서비스로 보내나?"             | **NGINX Gateway Fabric** | L7 (HTTP/TCP/UDP 라우팅) |

```
[외부 클라이언트]
     │  https://app.example.com
     ▼
[ MetalLB VIP 10.0.0.200 ]        ← ① MetalLB가 LoadBalancer 서비스에 외부 IP 부여
     │  (ARP/L2 또는 BGP로 광고)
     ▼
[ NGF 데이터플레인(NGINX) Service(LoadBalancer) ]
     │  Gateway / HTTPRoute 규칙으로 라우팅
     ▼
[ 백엔드 Service → Pods ]          ← ② NGF가 L7 라우팅
```

> 클라우드(EKS/GKE/AKS)에서는 ①을 클라우드 LB가 자동 처리하지만, **베어메탈/온프레미스에는 그 구현이 없습니다.** 그 공백을 MetalLB가 채웁니다.

---

## 2. MetalLB — 쓰는 이유와 방식

### 2.1 왜 쓰나

쿠버네티스 `Service`의 `type: LoadBalancer`는 "외부 IP를 하나 할당해 달라"는 **요청만** 정의할 뿐, 실제 할당은 클라우드 프로바이더가 구현합니다. 베어메탈에는 그 프로바이더가 없으므로, 그냥 두면 LoadBalancer 서비스의 `EXTERNAL-IP`가 영원히 `<pending>` 상태가 됩니다. **MetalLB는 이 LoadBalancer 구현을 베어메탈에 제공**하는 컴포넌트입니다.

### 2.2 동작 방식 — L2(ARP) vs BGP

| 모드         | 동작                                                              | 특징                                   | 요구사항       |
| ------------ | ----------------------------------------------------------------- | -------------------------------------- | -------------- |
| **L2 (ARP)** | 한 노드가 VIP를 책임지고 ARP로 응답, 장애 시 다른 노드로 페일오버 | 단순, Active/Passive(한 노드로만 유입) | 동일 L2 서브넷 |
| **BGP**      | 라우터와 BGP 피어링해 VIP 경로 광고, ECMP로 분산                  | Active/Active, 대규모 적합             | BGP 라우터     |

> 앞서 다룬 kube-vip이 주로 **컨트롤 플레인 VIP**를 위한 것이라면, MetalLB는 **워크로드 서비스(type LoadBalancer)** 의 외부 IP 할당에 초점이 있습니다.

### 2.3 설치 및 구성

```bash
# Helm 설치 예시
helm repo add metallb https://metallb.github.io/metallb
helm install metallb metallb/metallb -n metallb-system --create-namespace
```

설치 후 **IP 풀**과 **광고 방식**을 CRD로 정의합니다(구버전 ConfigMap 방식은 더 이상 사용하지 않음).

```yaml
# metallb-config.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 10.0.0.200-10.0.0.250 # 외부로 노출할 IP 대역
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement # L2(ARP) 모드 광고
metadata:
  name: l2-adv
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-pool
```

이제 클러스터의 어떤 `type: LoadBalancer` 서비스든 이 풀에서 IP를 받습니다. BGP를 쓰려면 `L2Advertisement` 대신 `BGPAdvertisement` + `BGPPeer`를 정의합니다.

---

## 3. NGINX Gateway Fabric (NGF) — 쓰는 이유와 방식

### 3.1 왜 쓰나 — Gateway API의 표준 구현체

NGINX Gateway Fabric은 <cite index="19-1">NGINX를 데이터 플레인으로 사용하는 Gateway API 구현체로, Gateway·GatewayClass·HTTPRoute·GRPCRoute·TCPRoute·TLSRoute·UDPRoute 등 핵심 Gateway API 리소스를 구현</cite>합니다. 즉 Ingress가 아니라 **차세대 표준인 Gateway API**로 L7 트래픽을 다루기 위한 게이트웨이입니다.

핵심 장점:

- **컨트롤/데이터 플레인 분리 아키텍처**: <cite index="22-1">컨트롤 플레인은 Gateway API 리소스를 감시하는 쿠버네티스 컨트롤러이고, Gateway마다 NGINX 데이터 플레인 배포를 동적으로 프로비저닝하며, 설정은 gRPC로 안전하게 전달(기본 TLS)</cite>합니다. 운영 격리와 확장성이 좋습니다.
- **멀티 프로토콜**: HTTP뿐 아니라 <cite index="16-1">TCP/UDP 라우팅, Rate Limiting, 세션 지속성(Sticky Cookie) 등 프로덕션 기능</cite>을 표준 리소스로 제공.
- **표준 정합성**: <cite index="15-1">NGF 2.3.0 기준 Gateway API 의존성을 v1.4.x에 맞춰 최신 GA 스펙과 정합</cite>하며, <cite index="15-1">일반 사용 가능(GA) 상태의 소수 Gateway API 구현체 중 하나</cite>입니다.
- **ingress-nginx에서의 자연스러운 전환 경로**: <cite index="27-1">최소 변경 전환에는 NGINX Gateway Fabric이 자연스러운 선택</cite>으로 꼽힙니다.

### 3.2 설치 및 구성

**1) 먼저 Gateway API CRD를 설치**합니다(클러스터에 표준 CRD가 없으면 NGF가 동작하지 않음).

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml
```

**2) NGF 설치** (Helm OCI 차트 권장).

```bash
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --namespace nginx-gateway --create-namespace
```

**3) 데이터 플레인 서비스를 LoadBalancer로 노출** → 여기서 **MetalLB가 외부 IP를 부여**합니다. (NGF의 `NginxProxy`/서비스 설정 또는 Gateway의 인프라 설정으로 서비스 타입을 LoadBalancer로 지정)

### 3.3 라우팅 리소스 예제 (Gateway API)

```yaml
# 1) GatewayClass — 이 클래스를 NGF가 처리
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: nginx
spec:
  controllerName: gateway.nginx.org/nginx-gateway-controller
---
# 2) Gateway — 진입점(리스너) 정의. 이 Gateway의 Service가 MetalLB VIP를 받음
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  namespace: default
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: "app.example.com"
      allowedRoutes:
        namespaces:
          from: Same
---
# 3) HTTPRoute — 경로 기반 라우팅 규칙(앱 팀 소유)
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: default
spec:
  parentRefs:
    - name: app-gateway
  hostnames:
    - "app.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api-svc
          port: 8080
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web-svc
          port: 80
```

### 3.4 검증

```bash
kubectl get gateway app-gateway            # PROGRAMMED=True 확인
kubectl get svc -n default                 # Gateway 데이터플레인 Service의 EXTERNAL-IP(MetalLB VIP) 확인
curl -H "Host: app.example.com" http://<MetalLB-VIP>/api
```

`Gateway`가 `Programmed`이고 그 Service의 `EXTERNAL-IP`에 MetalLB 풀의 IP가 붙으면, 외부 트래픽이 NGF를 거쳐 HTTPRoute 규칙대로 백엔드로 라우팅됩니다.

---

## 4. 왜 Ingress 방식을 더 이상 권장하지 않는가

### 4.1 핵심: "Ingress API 폐기"가 아니라 "전환 권고 + 대표 컨트롤러 은퇴"

용어를 정확히 구분해야 합니다.

- **Ingress API(쿠버네티스 리소스)**: <cite index="24-1">2020년(K8s 1.19) GA가 되었고 지금도 K8s에 남아 있으며 당장 폐기/제거 계획은 없으나, 더 이상 기능 개발이 없는 "feature-frozen" 상태</cite>입니다. 즉 **죽은 건 아니지만 미래가 없는** API입니다.
- **ingress-nginx(가장 널리 쓰인 컨트롤러)**: <cite index="27-1">2026년 3월 24일 EOL에 도달했고, 저장소는 read-only로 전환되어 신규 기능·버그 수정·CVE 패치가 더 이상 제공되지 않습니다.</cite>

쿠버네티스 운영 위원회·보안 대응 위원회는 강하게 경고했습니다: <cite index="32-1">2026년 3월 Ingress NGINX가 은퇴하며, 은퇴 이후에는 어떤 종류의 업데이트도 없으므로 Gateway API 또는 유지되는 서드파티 컨트롤러로의 마이그레이션을 즉시 시작해야 한다</cite>고 밝혔고, <cite index="32-1">은퇴 후에도 Ingress NGINX에 남는 것은 공격에 취약해지는 선택이며, 어떤 대안도 완전한 드롭인 교체가 아니다</cite>라고 명시했습니다.

### 4.2 Ingress 모델 자체의 근본적 한계

1. **annotation 기반의 비표준성**: <cite index="29-1">Ingress API는 annotation에 크게 의존하는데, 이 annotation들은 프로젝트마다 제각각이라 구현체를 바꾸면 예측 불가능하게 동작</cite>합니다. 벤더 간 이식성이 낮습니다.
2. **보안 부채**: <cite index="24-1">ingress-nginx가 인기를 얻게 한 "snippet"(annotation으로 raw NGINX 설정 주입) 기능이 오늘날 설정 인젝션 공격을 허용하는 중대한 보안 위험으로 간주</cite>됩니다. 실제로 <cite index="29-1">Wiz Research가 annotation 기반 인증/UID 설정 관련 다수의 CVE를 공개</cite>했습니다.
3. **상태(status) 부재 → 트러블슈팅 곤란**: <cite index="29-1">제대로 된 status 필드가 없어 Ingress가 동작하지 않는 이유를 파악하기 어렵습니다.</cite>
4. **HTTP 한정·역할 분리 부재**: <cite index="30-1">Ingress는 초기 쿠버네티스 시절 기본 HTTP(s) 라우팅만 지원하도록 태어나, 서비스 메시·멀티프로토콜·통합 게이트웨이 거버넌스 같은 현대적 요구를 충족하기 어렵습니다.</cite>
5. **유지보수 한계**: <cite index="24-1">수백만 사용자에도 불구하고 프로젝트가 사실상 한두 명의 자원봉사자에 의해 유지되던 구조</cite>가 은퇴의 직접 원인이 되었습니다.

### 4.3 Gateway API가 해결하는 점

Gateway API는 annotation 더미가 아니라 **타입이 명확한 CRD**로 모델링되며, 핵심은 **역할 분리(role-oriented)** 입니다.

- **GatewayClass**(인프라 제공자) / **Gateway**(클러스터 운영자) / **HTTPRoute**(앱 개발자)로 책임이 분리되어, 쿠버네티스 네이티브 RBAC와 잘 맞습니다.
- HTTP/TCP/UDP/gRPC/TLS 등 **멀티 프로토콜**을 표준 리소스로 다룹니다.
- 구현체 간 동작이 표준화되어 **이식성**이 높습니다.

> 다만 전환 시 주의점도 있습니다. <cite index="26-1">Gateway API는 인증서를 (Ingress처럼) 앱별 라우트가 아니라 중앙 Gateway 인스턴스에 정의하도록 표준화하므로, 새 인증서로 앱을 배포할 때 중앙 Gateway 리소스 업데이트가 필요한 2단계 과정이 되어 자체 완결형 배포 자동화가 깨질 수 있습니다.</cite>

### 4.4 마이그레이션 도구

수작업 전환의 부담을 줄이기 위해 SIG-Network가 도구를 제공합니다. <cite index="27-1,31-1">2026년 3월 20일 ingress2gateway 1.0이 릴리스되어 CORS·backend TLS·정규식 매칭·경로 재작성 등 30개 이상의 일반 annotation을 지원</cite>하며, Ingress 리소스를 Gateway API로 변환하면서 변환 불가한 설정을 경고해 줍니다.

---

## 5. 요약

| 항목                    | 핵심                                                                                                                                                                                               |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MetalLB를 쓰는 이유** | 베어메탈엔 `type: LoadBalancer` 구현이 없음 → 외부 IP를 할당해 주는 LB 구현을 제공(L2/ARP 또는 BGP)                                                                                                |
| **NGF를 쓰는 이유**     | 차세대 표준 Gateway API의 GA 구현체. 컨트롤/데이터 플레인 분리, 멀티프로토콜, 역할 분리, ingress-nginx의 자연스러운 후속                                                                           |
| **둘의 관계**           | MetalLB = L3/L4(외부 IP 확보), NGF = L7(요청 라우팅). MetalLB가 NGF 데이터플레인 Service에 VIP를 부여                                                                                              |
| **구성 순서**           | ① MetalLB 설치 + IPAddressPool/L2Advertisement → ② Gateway API CRD 설치 → ③ NGF 설치 → ④ GatewayClass/Gateway/HTTPRoute 정의                                                                       |
| **Ingress 비권장 이유** | Ingress API는 feature-frozen(제거는 아님)이고 대표 컨트롤러 ingress-nginx가 2026년 3월 EOL. annotation 비표준성·snippet 보안 부채·CVE·status 부재·HTTP 한정 등 모델 한계로 Gateway API로 전환 권고 |

> **한 줄 결론**: 베어메탈에서 MetalLB는 "외부에서 닿을 IP"를, NGINX Gateway Fabric은 "그 IP로 들어온 요청의 L7 라우팅"을 담당합니다. Ingress 자체가 즉시 사라지는 것은 아니지만 기능이 동결되었고 가장 많이 쓰이던 ingress-nginx가 EOL에 도달했으므로, 신규 구성은 처음부터 Gateway API(NGF 등) 기반으로 가는 것이 권장됩니다.

---

## 참고: Wildcard Domain 방식 적용 예시

![Wildcard Domain](./image/ngf-wildcard.png)
