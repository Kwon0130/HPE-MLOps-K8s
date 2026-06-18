# RKE2에서 kube-vip(VIP LB)를 사용하는 이유와 구성 방식

> RKE2로 HA 클러스터를 구성할 때 kube-vip 같은 VIP 로드밸런서가 "왜 필요한지", 그리고 "어떻게 동작·구성하는지"를 설치·운영 관점에서 정리

## 1. 왜 VIP LB가 필요한가 — 문제 정의

### 1.1 컨트롤 플레인의 단일 엔드포인트 문제

HA RKE2 클러스터는 **여러 개의 server(컨트롤플레인) 노드**가 각각 다음을 띄웁니다.

- `kube-apiserver` → **6443** (Kubernetes API)
- RKE2 **supervisor / 등록(registration) 포트** → **9345** (노드 조인 시 사용)

문제는 이 API를 사용하는 모든 클라이언트가 **하나의 안정적인 주소**를 필요로 한다는 점입니다.  
예) 포탈 (k8s Rest API) -> kube-apiserver(6443 port)

- `kubectl`(kubeconfig의 `server:` 필드)
- 각 노드의 `kubelet`, `rke2-agent`
- 클러스터 내부 컨트롤러, 외부 CI/CD, Rancher 등

만약 kubeconfig나 agent 설정에 특정 server 노드의 IP(`https://10.0.0.11:6443`)를 하드코딩하면, **그 노드가 곧 단일 장애점(SPOF)** 이 됩니다. 해당 노드가 죽으면 API 자체는 다른 server에서 살아있어도 클라이언트는 접속하지 못합니다.

```
        ┌─ kubectl / kubelet / agent ─┐   ← "어디로 접속해야 하지?"
        │  하나의 안정적인 주소가 필요   │
        └──────────────┬───────────────┘
                       ▼
              [ VIP : 10.0.0.100 ]   ← 떠다니는 가상 IP
                ┌──────┼──────┐
                ▼      ▼      ▼
            server1 server2 server3   (각각 apiserver:6443 / supervisor:9345)
```

### 1.2 그래서 "API 엔드포인트 앞단의 LB"가 필요하다

이 LB의 선택지는 보통 다음과 같습니다.

| 방식                      | 특징                                               | 온프레미스 적합성        |
| ------------------------- | -------------------------------------------------- | ------------------------ |
| 클라우드 LB (ELB/GCLB 등) | 매니지드, 가장 단순                                | 클라우드에서만           |
| 하드웨어 / 외부 LB        | 안정적이나 별도 장비·비용                          | 가능하나 무겁다          |
| keepalived + haproxy      | 전통적, 노드 외부에 별도 데몬                      | 가능 (구성 복잡)         |
| **kube-vip**              | **클러스터 내부에서 VIP 제공, 외부 인프라 불필요** | **베어메탈/엣지에 최적** |

**kube-vip의 핵심 가치**: 외부 LB 장비나 클라우드 LB 없이, **쿠버네티스 노드 자체가 VIP를 띄워** API 엔드포인트의 HA를 만들어 줍니다. 온프레미스·베어메탈·엣지처럼 클라우드 LB가 없는 환경에서 특히 유용합니다.

---

## 2. kube-vip이 하는 두 가지 별개의 역할

kube-vip은 이름은 하나지만 **목적이 다른 두 가지 일**을 할 수 있습니다. 혼동하기 쉬우므로 분리해서 이해해야 합니다.

| 역할                       | 대상                                           | 비고                             |
| -------------------------- | ---------------------------------------------- | -------------------------------- |
| **① 컨트롤 플레인 VIP**    | `kube-apiserver`(6443) + supervisor(9345)의 HA | 본 문서의 핵심 주제              |
| **② Service LoadBalancer** | `type: LoadBalancer` 서비스에 외부 IP 할당     | MetalLB와 동일한 영역(대체/병행) |

> 즉 kube-vip은 "API 엔드포인트용 VIP"와 "워크로드 서비스용 LB"를 둘 다 담당할 수 있습니다. RKE2 HA의 출발점은 거의 항상 **①번(컨트롤 플레인 VIP)** 입니다.

---

## 3. kube-vip의 동작 방식 — ARP(L2) vs BGP(L3)

kube-vip은 VIP를 네트워크에 "광고(advertise)"하는 방식으로 두 가지 모드를 가집니다.

### 3.1 ARP 모드 (Layer 2)

```
VIP 10.0.0.100 은 한 시점에 단 하나의 리더 노드에만 바인딩됨
리더(server1)가 ARP 응답으로 "10.0.0.100 은 내 MAC" 이라고 알림
        │
   리더 장애 발생
        ▼
leader election → server2 가 새 리더
server2 가 Gratuitous ARP 송출 → 스위치 ARP 테이블 갱신
VIP 가 server2 로 "이동"
```

- **방식**: kube-vip 인스턴스들이 **리더 선출(leader election)** 을 거쳐, 리더 노드가 VIP에 대한 ARP 요청에 응답.
- **페일오버**: 리더가 죽으면 새 리더가 **Gratuitous ARP**를 보내 스위치의 ARP 테이블을 갱신 → VIP가 다른 노드로 이동.
- **트래픽 패턴**: **Active/Passive** — 한 번에 한 노드만 VIP 트래픽 수신.
- **요구사항**: 모든 노드가 **같은 L2 서브넷**에 있어야 함. 별도 네트워크 장비 설정 불필요.
- **적합**: 소규모·베어메탈·엣지. 가장 간단하게 시작.

### 3.2 BGP 모드 (Layer 3)

- **방식**: kube-vip이 ToR 라우터와 **BGP 피어링**을 맺고 VIP 경로를 광고.
- **트래픽 패턴**: 라우터의 **ECMP**로 여러 노드에 분산 → **Active/Active** 가능.
- **요구사항**: BGP를 지원하는 네트워크 인프라(라우터/스위치) 필요.
- **적합**: 대규모, L2 도메인을 넘는 라우팅 환경, 더 높은 처리량/분산이 필요할 때.

| 비교 항목     | ARP (L2)       | BGP (L3)            |
| ------------- | -------------- | ------------------- |
| 네트워크 요구 | 동일 L2 서브넷 | BGP 라우터          |
| 트래픽 분산   | Active/Passive | Active/Active(ECMP) |
| 구성 난이도   | 낮음           | 중간~높음           |
| 페일오버 수단 | Gratuitous ARP | BGP 경로 재광고     |
| 권장 환경     | 소규모/엣지    | 대규모/멀티랙       |

---

## 4. RKE2 + kube-vip 구성 방식 (컨트롤 플레인 VIP)

### 4.1 핵심 난제: "닭과 달걀(chicken-and-egg)" 문제

컨트롤 플레인 VIP에는 부트스트랩 순서 문제가 있습니다.

> **VIP를 통해 클러스터에 접속하고 싶은데, VIP를 띄우는 kube-vip은 클러스터 위에서 돈다.**
> 아직 API가 준비되지 않은 시점에도 VIP가 떠 있어야 첫 server가 부트스트랩되고 다른 노드가 조인할 수 있다.

해결책: kube-vip을 **DaemonSet이 아니라 static pod**로 컨트롤플레인 노드에 배치합니다. static pod는 kubelet이 API 서버와 무관하게 직접 기동하므로, 클러스터가 완전히 뜨기 전에도 VIP를 확보할 수 있습니다.

RKE2의 두 가지 매니페스트 경로를 구분하는 것이 중요합니다.

| 경로                                         | 용도                                 | kube-vip 적용                      |
| -------------------------------------------- | ------------------------------------ | ---------------------------------- |
| `/var/lib/rancher/rke2/agent/pod-manifests/` | **static pod** (kubelet이 직접 기동) | **컨트롤 플레인 VIP** 권장         |
| `/var/lib/rancher/rke2/server/manifests/`    | RKE2 deploy controller가 자동 apply  | Service LB용 DaemonSet 배포에 적합 |

### 4.2 1단계 — 첫 server 노드의 RKE2 config에 VIP를 SAN으로 등록

apiserver 인증서가 VIP 주소에 대해서도 유효해야 하므로 `tls-san`에 **반드시 VIP를 포함**합니다. 누락 시 VIP로 접속할 때 인증서 검증 오류가 납니다.

```yaml
# /etc/rancher/rke2/config.yaml  (첫 server 노드)
token: my-shared-cluster-secret
tls-san:
  - 10.0.0.100 # ← kube-vip이 띄울 VIP
  - k8s-api.example.com # (선택) VIP에 매핑된 DNS
```

### 4.3 2단계 — kube-vip static pod 매니페스트 배치

컨트롤플레인 노드에 static pod 매니페스트를 둡니다(아래는 ARP 모드 예시 골격).

```yaml
# /var/lib/rancher/rke2/agent/pod-manifests/kube-vip.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-vip
  namespace: kube-system
spec:
  hostNetwork: true # 호스트 네트워크에서 VIP를 다뤄야 함
  containers:
    - name: kube-vip
      image: ghcr.io/kube-vip/kube-vip:vX.Y.Z
      args: ["manager"]
      env:
        - { name: vip_arp, value: "true" } # ARP(L2) 모드
        - { name: vip_interface, value: "eth0" } # VIP를 올릴 NIC
        - { name: vip_address, value: "10.0.0.100" }
        - { name: port, value: "6443" } # apiserver 포트
        - { name: cp_enable, value: "true" } # 컨트롤 플레인 VIP 역할
        - { name: vip_leaderelection, value: "true" } # 리더 선출 활성화
      securityContext:
        capabilities:
          add: ["NET_ADMIN", "NET_RAW"] # VIP 바인딩에 필요
```

> 실무에서는 kube-vip이 제공하는 매니페스트 생성 명령(예: `kube-vip manifest pod ...`)으로 위 파일을 생성한 뒤 경로에 배치하는 것이 일반적입니다. 이미지 태그·인터페이스·VIP는 환경에 맞게 치환합니다.

### 4.4 3단계 — 추가 server / agent 노드를 VIP로 조인

이제 VIP가 안정적인 엔드포인트이므로, 나머지 노드는 개별 server IP가 아니라 **VIP**를 바라보게 합니다. RKE2 등록은 **9345 포트(supervisor)** 를 사용한다는 점에 주의합니다.

```yaml
# /etc/rancher/rke2/config.yaml  (추가 server 또는 agent 노드)
server: https://10.0.0.100:9345 # ← VIP:supervisor 포트로 등록
token: my-shared-cluster-secret
tls-san:
  - 10.0.0.100
```

이후 `kubeconfig`의 `server:` 도 `https://10.0.0.100:6443`(VIP:apiserver)으로 맞추면, 어느 server 노드가 죽어도 클라이언트는 끊김 없이 살아있는 노드로 페일오버됩니다.

### 4.5 (선택) kube-vip의 컨트롤 플레인 로드밸런싱

kube-vip은 VIP를 한 노드에 띄우는 것을 넘어, **API 트래픽을 모든 컨트롤플레인 노드로 분산**하는 자체 로드밸런싱 기능(`lb_enable` 계열 옵션)을 제공하기도 합니다. 이 기능은 kube-vip이 **자체적으로 커널 IPVS 모듈을 사용**해 구현합니다 — 이 점이 다음 장의 IPVS 이슈와 연결됩니다.

---

## 5. ⚠️ IPVS deprecation(k8s 1.35)과 kube-vip의 관계 — 흔한 혼동 정리

이전에 살펴보셨던 1.35 IPVS 변경과 kube-vip을 헷갈리기 쉬워 명확히 구분합니다. **두 개의 서로 다른 IPVS 소비자**가 있습니다.

| 구분                                | 무엇이 IPVS를 쓰나                          | 1.35 변경의 영향                                      |
| ----------------------------------- | ------------------------------------------- | ----------------------------------------------------- |
| **kube-proxy의 `ipvs` 프록시 모드** | 서비스 트래픽 라우팅을 IPVS로 처리          | **deprecated** → `nftables`로 마이그레이션 권장       |
| **kube-vip의 자체 컨트롤플레인 LB** | kube-vip이 직접 커널 IPVS로 API 트래픽 분산 | **kube-proxy 변경과 무관**, kube-vip 설정 변경 불필요 |

핵심 사실:

- <cite index="1-1">Kubernetes 1.35는 서비스 로드밸런싱을 위한 IPVS 프록시 모드를 deprecated 처리하며, 네트워크 팀에 nftables 기반 구현으로의 마이그레이션을 요구합니다.</cite> 다만 이는 **kube-proxy의 프록시 모드**에 대한 것입니다.
- <cite index="9-1">권장되는 조치는 kube-proxy의 모드를 `ipvs`에서 `nftables`로 전환하는 것</cite>이며, 리눅스 노드에서는 nftables가 이미 권장 모드입니다.
- kube-vip이 **자체적으로** 쓰는 IPVS는 kube-proxy의 IPVS 코드와 별개의 사용처이므로, **kube-vip의 VIP 동작(ARP/BGP) 및 설정은 그대로** 유지됩니다.

### 실무 조치 요약

1. **kube-vip 쪽**: ARP/BGP 기반 VIP 구성은 1.35에서도 변경 불필요.
2. **kube-proxy 쪽**: 클러스터가 IPVS 프록시 모드를 쓰고 있다면, kube-proxy ConfigMap의 `mode`를 `nftables`로 전환 (`kubectl edit configmap -n kube-system kube-proxy` → `mode: nftables` → 재시작). <cite index="7-1">nftables 모드로 전환 시 kube-proxy가 기존 iptables/ipvs 규칙을 정리하므로 노드 재부팅은 불필요합니다.</cite>
3. **전환 전 검증**: <cite index="1-1">서비스 메시·네트워크 정책 구현과 nftables의 호환성을 사전 테스트</cite>하고, nftables 모드는 비교적 최신 커널을 요구하므로 노드 커널 버전을 확인합니다.

---

## 6. 정리

| 질문                   | 답                                                                                                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **왜 쓰나?**           | HA RKE2에서 다중 server의 apiserver/supervisor에 대한 **단일·안정 엔드포인트(SPOF 제거)** 가 필요하고, 온프레미스/베어메탈엔 클라우드 LB가 없기 때문                       |
| **kube-vip의 강점은?** | 외부 LB 장비 없이 **클러스터 노드 자체가 VIP 제공**, 추가로 Service LB(MetalLB 역할)까지 겸할 수 있음                                                                      |
| **어떻게 동작?**       | ARP(L2, Active/Passive, 리더 선출) 또는 BGP(L3, Active/Active, ECMP)                                                                                                       |
| **RKE2 구성 핵심?**    | ① config.yaml의 `tls-san`에 VIP 등록 → ② static pod 경로(`/var/lib/rancher/rke2/agent/pod-manifests/`)에 kube-vip 배치 → ③ 나머지 노드는 `server: https://VIP:9345`로 조인 |
| **IPVS 1.35 이슈는?**  | kube-proxy IPVS 모드 deprecation일 뿐, **kube-vip 설정과 무관**. kube-proxy만 nftables로 전환                                                                              |

> **한 줄 요약**: RKE2 HA에서 kube-vip은 "여러 컨트롤플레인을 하나의 떠다니는 IP로 묶어주는 가장 가벼운 방법"이며, static pod로 부트스트랩 순서 문제를 풀고 `tls-san`으로 인증서 정합성을 맞추는 것이 구성의 핵심입니다. 1.35의 IPVS 변경은 kube-proxy에 국한되므로 kube-vip 구성은 그대로 유지하면 됩니다.

kubevip를 활용한 API HA 구성 방식 사례
![kubevip](./image/kubevip.png)
