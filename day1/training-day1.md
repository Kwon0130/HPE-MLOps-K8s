# 1일차 - Kubernetes 클러스터 기본 구성

## Vanilla Kubernetes 와 RKE2 차이

> "Kubernetes를 어떻게 설치하고, 무엇을 직접 구성해야 하며, 어떻게 운영(업그레이드/HA/보안)하는가"라는 설치·구성 운영 관점에서 두 방식을 비교합니다.

### 한눈에 보는 핵심 비교표

| 항목               | Vanilla K8s (kubeadm)                                | RKE2                                                            |
| ------------------ | ---------------------------------------------------- | --------------------------------------------------------------- |
| 설치 방식          | `kubeadm init` / `kubeadm join` + 사전 준비 다수     | `curl ... \| sh` 또는 tarball + systemd 서비스                  |
| 컨테이너 런타임    | 별도 설치 필요(containerd/CRI-O)                     | **containerd 내장** (별도 설치 불필요)                          |
| 제어 플레인 구동   | static pod (kubeadm이 매니페스트 생성)               | **static pod** (rke2가 매니페스트 관리)                         |
| kubelet/kube-proxy | OS 패키지로 별도 설치·버전 관리                      | **바이너리에 포함**, rke2가 관리                                |
| etcd               | kubeadm이 static pod로 구성(또는 외부 etcd)          | **embedded etcd 내장**, 자동 부트스트랩                         |
| CNI                | **미포함** — 직접 설치(Calico/Cilium/Flannel 등)     | **내장**(기본 Canal, 옵션 Cilium/Calico/Multus)                 |
| Ingress            | 미포함                                               | **ingress-nginx 기본 번들**(비활성화 가능)                      |
| 인증서 관리        | kubeadm이 생성, 갱신은 운영자 책임이 큼              | **자동 발급·자동 회전(rotation)**                               |
| 보안 하드닝        | 기본값은 비강화. CIS 대응 수동                       | **CIS 벤치마크 기본 대응**, `profile: cis` 지원                 |
| FIPS 140-2         | 별도 빌드/구성 필요                                  | **FIPS 검증 바이너리 제공**                                     |
| 설정 방식          | `kubeadm` config(ClusterConfiguration 등)            | `/etc/rancher/rke2/config.yaml` 단일 파일                       |
| 업그레이드         | `kubeadm upgrade` + 노드별 수동 절차                 | 바이너리 교체/스크립트, 또는 system-upgrade-controller로 자동화 |
| HA(고가용성)       | 외부 LB + stacked/external etcd 직접 설계            | **server 노드 추가만으로 embedded etcd HA**                     |
| 에어갭 설치        | 이미지·패키지 미러링 직접 구축                       | **공식 air-gap tarball + 이미지 번들 제공**                     |
| 학습 난이도        | 높음(내부 동작 학습에 유리)                          | 중간(운영 표준화에 유리)                                        |
| 적합 환경          | 학습/연구, 완전 커스터마이즈, 클라우드 매니지드 대안 | 온프레미스, 규제/보안 환경, 엣지, 표준화된 다중 클러스터        |

### 설치 흐름 비교 - Vanilla Kubernetes (kubeadm)

설치 전에 운영자가 **직접** 처리해야 하는 사전 작업이 많습니다.

```bash
# 1) 커널/네트워크 사전 설정
sudo modprobe overlay br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# 2) swap 비활성화 (kubelet 요구사항)
sudo swapoff -a

# 3) 컨테이너 런타임 설치 (예: containerd) — 직접
sudo apt-get install -y containerd
containerd config default | sudo tee /etc/containerd/config.toml
# SystemdCgroup = true 로 수정 필요

# 4) kubeadm/kubelet/kubectl 설치 (저장소 등록 + 버전 핀)
sudo apt-get install -y kubeadm kubelet kubectl

# 5) 컨트롤플레인 부트스트랩
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# 6) CNI 별도 설치 (이걸 안 하면 노드가 NotReady)
kubectl apply -f https://.../calico.yaml

# 7) 워커 조인
sudo kubeadm join <CP_IP>:6443 --token ... --discovery-token-ca-cert-hash ...
```

**특징**: 런타임, CNI, sysctl, swap, cgroup 드라이버 정합성 등 **각 레이어의 책임이 운영자에게** 있습니다. 하나라도 어긋나면 노드가 `NotReady`가 되며, 디버깅 과정에서 쿠버네티스 내부 구조를 깊이 이해하게 됩니다(학습 측면 장점).

### 설치 흐름 비교 - RKE2

```bash
# --- Server(첫 컨트롤플레인) 노드 ---
curl -sfL https://get.rke2.io | sh -
systemctl enable --now rke2-server.service

# kubeconfig / kubectl 위치
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
/var/lib/rancher/rke2/bin/kubectl get nodes

# --- 추가 Server(HA) 또는 Agent(워커) 노드 ---
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
# /etc/rancher/rke2/config.yaml 에 server, token 지정 후
systemctl enable --now rke2-agent.service
```

**특징**: containerd, etcd, CNI, ingress, CoreDNS, 인증서가 **하나의 설치 단위로 함께** 들어옵니다. swap/sysctl 등 상당 부분을 설치 과정에서 처리하므로 사전 준비 부담이 작습니다.

### 컴포넌트 패키징 차이 (가장 본질적인 차이)

| 컴포넌트                                        | Vanilla                       | RKE2                                |
| ----------------------------------------------- | ----------------------------- | ----------------------------------- |
| 컨테이너 런타임                                 | 외부 설치·버전 독립 관리      | 내장 containerd                     |
| kube-apiserver / scheduler / controller-manager | static pod                    | static pod (rke2 supervisor가 관리) |
| etcd                                            | static pod 또는 외부 클러스터 | embedded etcd(자체 부트스트랩·백업) |
| kubelet                                         | OS 데몬으로 별도 설치         | rke2 프로세스가 관리                |
| CNI                                             | 직접 선택·설치                | 번들(기본 Canal)                    |
| CoreDNS / metrics-server / ingress              | 별도 배포                     | 번들 매니페스트로 자동 배포         |

RKE2는 제어 플레인 컴포넌트를 **supervisor 프로세스**가 static pod로 감독하므로, 컴포넌트 버전 정합성·기동 순서를 배포판이 보장합니다. Vanilla는 이 정합성을 운영자가 검증해야 합니다.

### Vanilla k8s 설정(Configuration) 방식 - kubeadm config 객체

```yaml
# kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.32.0
networking:
  podSubnet: 10.244.0.0/16
controlPlaneEndpoint: "k8s-vip:6443"
---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration
# ...
```

여러 종류의 설정 객체(ClusterConfiguration, InitConfiguration, JoinConfiguration, KubeletConfiguration, KubeProxyConfiguration)를 조합합니다. 표현력은 높지만 구조가 분산되어 있습니다.

### RKE2 설정(Configuration) 방식 - 단일 config.yaml

```yaml
# /etc/rancher/rke2/config.yaml
token: my-shared-secret
tls-san:
  - k8s-vip.example.com
  - 10.0.0.10
cni: cilium
profile: cis # CIS 하드닝 프로파일
disable:
  - rke2-ingress-nginx # 번들 컴포넌트 선택적 비활성화
node-label:
  - "role=control-plane"
kube-apiserver-arg:
  - "audit-log-path=/var/log/kube-audit/audit.log"
```

대부분의 설정이 **한 파일**에 모이며, 컴포넌트별 추가 플래그는 `kube-apiserver-arg`, `kubelet-arg` 같은 패스스루(pass-through) 키로 주입합니다.

### 업그레이드

- **Vanilla**: `kubeadm upgrade plan` → `kubeadm upgrade apply` 후, 각 노드에서 kubelet/kubectl 패키지를 수동 업그레이드하고 `drain`/`uncordon`을 직접 수행. 런타임·CNI 호환성도 별도 확인.
- **RKE2**: 바이너리(또는 설치 스크립트) 재실행으로 교체하거나, **system-upgrade-controller** + `Plan` CRD로 노드 롤링 업그레이드를 선언적으로 자동화. Rancher로 관리 시 UI에서 일괄 처리.

### HA 구성

- **Vanilla**: 외부 로드밸런서(또는 keepalived+haproxy)로 apiserver VIP를 구성하고, **stacked etcd** 또는 **external etcd** 토폴로지를 직접 설계·운영. etcd 백업/복구도 운영자 책임.
- **RKE2**: 첫 server 노드 기동 후, 추가 server 노드가 같은 `token`/`server` 엔드포인트로 조인하면 **embedded etcd가 자동으로 쿼럼을 구성**(보통 3 server). etcd 스냅샷 자동 생성·복구 기능 내장. 앞단 VIP/LB는 여전히 필요.

### 에어갭(air-gapped) 설치

- **Vanilla**: 이미지 레지스트리 미러링, OS 패키지 저장소 미러, CNI 이미지까지 **직접 수집·배포**.
- **RKE2**: 공식 **air-gap tarball**과 이미지 번들(`rke2-images*.tar`)을 제공. 사설 레지스트리 설정(`registries.yaml`)으로 폐쇄망 배포가 표준화되어 있음.

### 의사결정 가이드

**Vanilla Kubernetes가 적합한 경우**

- 쿠버네티스 내부 동작을 깊이 학습/연구해야 할 때
- 컴포넌트(런타임, CNI, etcd 토폴로지)를 완전히 커스터마이즈해야 할 때
- 이미 강력한 자동화(IaC/Ansible)와 플랫폼 팀이 있어 모든 레이어를 직접 통제하고자 할 때

**RKE2가 적합한 경우**

- 온프레미스·엣지·폐쇄망에서 **표준화된 다중 클러스터**를 운영할 때
- **CIS/FIPS/STIG** 등 보안 컴플라이언스가 요구사항일 때
- 설치·HA·업그레이드·에어갭의 운영 부담을 줄이고 싶을 때
- Rancher 생태계(Fleet, system-upgrade-controller 등)와 연계할 때

## api용 vip 사용 이유

kubevip를 활용한 API HA 구성 방식
![kubevip](./image/kubevip.png)

## nfs csi 드라이버 구성방법, san과 차이

## metallb, ngf 사용이유

## ingress를 사용하지 않는 이유
