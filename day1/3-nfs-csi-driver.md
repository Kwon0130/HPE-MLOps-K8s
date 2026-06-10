# Kubernetes CSI Driver - NFS 방식의 이유

---

## 1. K8s에서 CSI를 주로 NFS 방식으로 구성하는 이유

### 1.1 ReadWriteMany(RWX) — 가장 결정적인 이유

쿠버네티스 볼륨의 접근 모드는 크게 RWO(단일 노드 읽기/쓰기), ROX(다중 노드 읽기), **RWX(다중 노드 읽기/쓰기)** 가 있습니다.

- **블록(SAN) 스토리지**: 대개 **RWO만** 지원 → 하나의 PVC를 여러 노드의 파드가 동시에 쓸 수 없음.
- **NFS(파일) 스토리지**: **RWX를 네이티브로 지원** → 여러 노드에 분산된 여러 파드가 같은 볼륨을 동시에 마운트/쓰기 가능.

여러 파드가 같은 데이터를 공유해야 하는 워크로드(공유 데이터셋, 모델 아티팩트/체크포인트, 공용 업로드 폴더, CI 캐시, 웹 콘텐츠 등)에서는 RWX가 사실상 필수이고, 이때 NFS가 가장 손쉬운 답입니다.

### 1.2 단순함과 보편성

- NFS는 수십 년 검증된 성숙한 파일 프로토콜로, 거의 모든 NAS 장비·리눅스 서버가 export를 지원합니다.
- 별도의 스토리지 패브릭(FC), HBA 카드, iSCSI 이니시에이터 구성 같은 부담이 없습니다.
- **표준 이더넷/TCP/IP**만 있으면 동작하므로 온프레미스·베어메탈·엣지에서 진입 장벽이 낮습니다.

### 1.3 가볍고 빠른 동적 프로비저닝

`csi-driver-nfs`는 PVC가 생성되면 <cite index="10-1">NFS 서버에 새 하위 디렉터리(sub directory)를 만들어 동적 프로비저닝을 수행</cite>합니다. 즉 LUN을 잘라내고 → 노드에 attach → 포맷하는 블록 방식과 달리, **디렉터리 생성 한 번**으로 끝나 매우 가볍고 빠릅니다.

### 1.4 비용·재사용·이식성

- 이미 보유한 NAS/파일 서버를 그대로 재활용할 수 있어 별도 SAN 투자 없이 시작 가능.
- 온프레미스와 클라우드 양쪽에서 같은 방식으로 동작해 이식성이 좋음.

### 1.5 MLOps 관점의 적합성

학습 데이터셋, 사전학습 모델, 체크포인트, 노트북 작업 공간처럼 **여러 트레이닝 파드/노드가 동일 데이터를 공유**하는 패턴이 흔하므로, RWX를 제공하는 NFS가 자연스러운 선택지가 됩니다.

### ⚠️ 단, 만능은 아님 (주의점)

| 한계        | 설명                                                                                    |
| ----------- | --------------------------------------------------------------------------------------- |
| 성능        | 네트워크 파일 프로토콜 특성상 **지연(latency)** 이 있고 고IOPS 워크로드(DB 등)엔 부적합 |
| 단일 장애점 | NFS 서버 자체가 SPOF/병목이 될 수 있음 → HA NAS 또는 이중화 필요                        |
| 일관성      | 다중 쓰기 시 파일 잠금/일관성 의미를 애플리케이션이 고려해야 함                         |

---

## 2. CSI 구성에서 NFS와 SAN 방식의 차이

여기서 "SAN 방식"은 iSCSI/FC/NVMe-oF로 **블록 디바이스**를 제공하는 블록 스토리지 CSI를 의미합니다.

| 구분                 | NFS (파일 스토리지)                                 | SAN (블록 스토리지)                            |
| -------------------- | --------------------------------------------------- | ---------------------------------------------- |
| 스토리지 계층        | 파일 레벨(NAS)                                      | 블록 레벨(SAN)                                 |
| 프로토콜             | NFSv3 / NFSv4 over TCP/IP                           | iSCSI / FC / NVMe-oF                           |
| 파드가 받는 것       | **마운트된 공유 파일시스템**                        | **원시(raw) 블록 디바이스**                    |
| 파일시스템 생성 주체 | NFS 서버가 이미 보유                                | **노드가 `mkfs`로 포맷**(ext4/xfs 등)          |
| 접근 모드            | **RWX** / RWO / ROX                                 | 주로 **RWO**(단일 노드)                        |
| 다중 노드 동시 쓰기  | 네이티브 지원                                       | 불가(클러스터 FS 없이는 위험)                  |
| 성능 특성            | 처리량 중심, 상대적 고지연                          | **저지연·고IOPS**                              |
| 적합 워크로드        | 공유 데이터, ML 데이터셋, 웹/정적 콘텐츠, CI 산출물 | 데이터베이스, 지연 민감, 단일 writer           |
| 프로비저닝 동작      | 하위 디렉터리 생성                                  | LUN/볼륨 생성 → attach → 포맷                  |
| 하드웨어 요구        | 표준 이더넷                                         | (FC면) 전용 패브릭/HBA, (iSCSI면) 이니시에이터 |
| attach/detach        | 마운트로 빠름                                       | attach/detach + multipath 처리 필요            |
| 스냅샷/클론          | 드라이버·서버 기능에 의존                           | 보통 어레이 레벨의 풍부한 기능                 |
| 운영 복잡도·비용     | 낮음                                                | 상대적으로 높음                                |

### 핵심 차이를 한 문장으로

- **NFS = "공유 폴더를 여러 파드가 함께 쓴다"** → 협업·공유·RWX에 강함.
- **SAN = "전용 디스크를 한 파드가 독점한다"** → 성능·단일 writer·DB에 강함.

> 참고: NetApp Trident, Dell, Pure Storage 등 엔터프라이즈 스토리지는 파일(NFS)과 블록(iSCSI)을 모두 노출하고 **자체 CSI 드라이버**를 제공하기도 합니다. 본 문서의 `csi-driver-nfs`는 특정 벤더에 묶이지 않는 **범용 NFS 드라이버**입니다.

---

## 3. csi-driver-nfs 설치 및 구성

> 대상: <cite index="10-1">기존에 구성된 NFSv3 또는 NFSv4 서버가 이미 존재</cite>해야 하며, CSI 플러그인 이름은 `nfs.csi.k8s.io`, 프로젝트 상태는 **GA**입니다. <cite index="10-1">master 브랜치 및 v4.13.2는 Kubernetes 1.21+ 를 지원</cite>합니다.

### 3.1 사전 준비(Prerequisites)

1. **NFS 서버**: 모든 워커 노드에서 접근 가능한 NFS export 준비 (예: `10.0.0.50:/exports/k8s`).
2. **노드의 NFS 클라이언트 유틸리티**: 각 노드에서 `mount.nfs`가 동작해야 함.
   - Debian/Ubuntu: `apt-get install -y nfs-common`
   - RHEL/Rocky: `dnf install -y nfs-utils`
3. **kubectl / (선택) Helm** 준비.

### 3.2 설치 방법 A — kubectl (원격 스크립트, 가장 간단)

저장소가 제공하는 설치 스크립트를 버전 지정해 실행합니다.

```bash
# v4.13.2 원격 설치
curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/v4.13.2/deploy/install-driver.sh | bash -s v4.13.2 --
```

폐쇄망 등에서 로컬 설치가 필요하면:

```bash
git clone https://github.com/kubernetes-csi/csi-driver-nfs.git
cd csi-driver-nfs
./deploy/install-driver.sh v4.13.2 local
```

### 3.3 설치 방법 B — Helm (옵션 제어가 쉬움)

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --namespace kube-system \
  --version 4.13.2
```

> **주의**: <cite index="13-1">4.11.0 버전부터 Helm 차트 릴리스에서 `v` 접두사가 제거되어 semver를 따릅니다.</cite> 따라서 `--version v4.13.2`가 아니라 **`--version 4.13.2`** 로 지정합니다.

자주 쓰는 Helm 옵션:

| 목적                                | 플래그                                                        |
| ----------------------------------- | ------------------------------------------------------------- |
| 컨트롤러 HA(2 레플리카)             | `--set controller.replicas=2`                                 |
| 컨트롤플레인 노드에서 컨트롤러 실행 | `--set controller.runOnControlPlane=true`                     |
| 스냅샷 컨트롤러 활성화              | `--set externalSnapshotter.enabled=true`                      |
| StorageClass 동시 생성              | `--set storageClass.create=true` (또는 `storageClasses` 배열) |

### 3.4 설치 확인

```bash
kubectl -n kube-system get pod -o wide -l app=csi-nfs-controller
kubectl -n kube-system get pod -o wide -l app=csi-nfs-node
```

`csi-nfs-controller`(Deployment)와 각 노드의 `csi-nfs-node`(DaemonSet) 파드가 모두 `Running`이면 정상입니다.

```bash
# CSI 드라이버 등록 확인
kubectl get csidrivers nfs.csi.k8s.io
```

### 3.5 StorageClass 생성

NFS 서버 주소와 export 경로를 파라미터로 지정합니다.

```yaml
# storageclass-nfs.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: 10.0.0.50 # NFS 서버 주소(또는 DNS)
  share: /exports/k8s # export 루트 경로
  # subDir: ${pvc.metadata.namespace}/${pvc.metadata.name}  # (선택) 하위 디렉터리 패턴
reclaimPolicy: Delete # 또는 Retain
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```

```bash
kubectl apply -f storageclass-nfs.yaml
```

> 볼륨 삭제 시 하위 디렉터리 처리 정책은 `delete`/`retain`/`archive` 중 선택할 수 있습니다(드라이버 기본값 `delete`).

### 3.6 PVC + 테스트 파드로 검증

```yaml
# pvc-nfs.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-nfs-dynamic
spec:
  accessModes:
    - ReadWriteMany # NFS의 강점: RWX
  resources:
    requests:
      storage: 10Gi
  storageClassName: nfs-csi
---
# pod-nfs.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-write-test
spec:
  containers:
    - name: writer
      image: busybox:stable
      command: ["sh", "-c", "echo hello > /mnt/nfs/test.txt && sleep 3600"]
      volumeMounts:
        - name: vol
          mountPath: /mnt/nfs
  volumes:
    - name: vol
      persistentVolumeClaim:
        claimName: pvc-nfs-dynamic
```

```bash
kubectl apply -f pvc-nfs.yaml -f pod-nfs.yaml

# 바인딩/마운트 확인
kubectl get pvc pvc-nfs-dynamic         # STATUS=Bound 확인
kubectl exec nfs-write-test -- cat /mnt/nfs/test.txt   # hello 출력
```

PVC가 `Bound`되고 NFS 서버의 export 아래에 PV에 해당하는 **하위 디렉터리**가 생성되면 동적 프로비저닝이 정상 동작하는 것입니다.

### 3.7 제거(Uninstall)

```bash
# kubectl로 설치한 경우
curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/v4.13.2/deploy/uninstall-driver.sh | bash -s v4.13.2 --

# Helm으로 설치한 경우
helm uninstall csi-driver-nfs -n kube-system
```

---

## 4. 요약

- **왜 NFS인가**: RWX(다중 노드 동시 쓰기) 네이티브 지원 + 단순/보편/저비용 + 디렉터리 생성만으로 끝나는 가벼운 동적 프로비저닝. 단, 고IOPS·DB엔 부적합하고 NFS 서버 SPOF에 유의.
- **NFS vs SAN**: NFS=공유 파일시스템(RWX, 협업/공유에 강함), SAN=전용 블록 디바이스(RWO, 저지연·고IOPS·DB에 강함).
- **설치 핵심**: ① NFS 서버 + 노드 nfs 클라이언트 준비 → ② kubectl 스크립트 또는 Helm(`--version 4.13.2`)으로 드라이버 설치 → ③ `server`/`share` 지정한 StorageClass 생성 → ④ RWX PVC로 검증.

---

[목차로 돌아가기](./training-day1.md)
