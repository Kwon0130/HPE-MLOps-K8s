# Ray/Kubeflow 학습 파드의 스토리지 구성 — hostPath · PVC · S3

> Ray나 Kubeflow가 배포한 학습 파드가 **데이터를 로드하거나(입력) 체크포인트·모델·로그를 기록할 때(출력)** 사용하는 스토리지를, hostPath / PVC / S3 세 방식으로 구성·사용하는 법을 정리합니다.

---

## 1. 먼저: 학습 파드의 스토리지 요구와 핵심 제약

| 용도           | 예                          | 특성                                 |
| -------------- | --------------------------- | ------------------------------------ |
| **입력(로드)** | 학습 데이터셋               | 대용량, 여러 워커가 **동시 읽기**    |
| **출력(기록)** | 체크포인트·모델·로그·메트릭 | 재시작/재스케줄 후에도 **유지** 필요 |
| **스크래치**   | 임시 캐시·셔플              | 빠르면 좋고, 휘발 가능               |

> ⭐ **분산 학습의 핵심 제약**: Ray 워커나 Kubeflow Training 워커는 **여러 노드에 분산**됩니다. 따라서 "모든 워커가 같은 데이터·체크포인트 경로를 본다"는 보장이 필요합니다. 이 한 가지가 세 방식의 적합성을 가릅니다.

```mermaid
flowchart TD
  subgraph N1["노드 A"]
    w1["worker-1"]
  end
  subgraph N2["노드 B"]
    w2["worker-2"]
  end
  hp["hostPath<br/>(노드 로컬 — 워커마다 다름 ❌)"]
  pvc["RWX PVC<br/>(NFS 등 — 공유 ✅)"]
  s3["S3/MinIO<br/>(객체 — 어디서나 ✅)"]
  w1 -.노드A 디스크.-> hp
  w2 -.노드B 디스크.-> hp
  w1 --> pvc
  w2 --> pvc
  w1 --> s3
  w2 --> s3
```

---

## 2. 방식 1 — hostPath (노드 로컬 디렉터리)

### 개념·동작

파드에 **노드의 호스트 파일시스템 경로**를 그대로 마운트합니다. 로컬 디스크(NVMe 등)에 직접 접근.

```yaml
# 파드 spec
volumes:
  - name: scratch
    hostPath:
      path: /mnt/local-nvme/scratch
      type: DirectoryOrCreate
containers:
  - name: trainer
    volumeMounts:
      - name: scratch
        mountPath: /scratch
# 일관성 위해 특정 노드에 고정 필요
nodeSelector:
  disktype: nvme
```

### 장단점

| 장점                                   | 단점                                                           |
| -------------------------------------- | -------------------------------------------------------------- |
| 가장 단순, **로컬 디스크라 매우 빠름** | **노드에 묶임** — 재스케줄 시 데이터 분실/불일치               |
| 추가 인프라 불필요                     | **노드 간 공유 불가** → 분산 학습 데이터에 부적합              |
| 고속 스크래치/캐시에 적합              | 호스트 FS 접근 = **보안 위험**, 이식성 낮음, 노드 장애 시 유실 |

### Ray/Kubeflow에서의 적합성

- **데이터/체크포인트 공유 용도로는 부적합**(워커마다 다른 노드 → 다른 디스크).
- **노드 로컬 고속 스크래치/캐시**(셔플 버퍼, 데이터 로컬 캐시)에는 유용. 단 노드 고정 필요.
- 휘발 임시 영역이면 `emptyDir`(특히 `medium: Memory` 또는 로컬 SSD) 도 대안.

> 결론: hostPath는 "빠른 노드 로컬 임시 공간"에만 제한적으로. 학습 데이터/모델 저장 용도로는 쓰지 않습니다.

---

## 3. 방식 2 — PVC (PersistentVolumeClaim)

### 개념·동작

CSI 드라이버 + StorageClass로 영구 볼륨을 동적 프로비저닝해 파드에 마운트. **접근 모드(access mode)** 가 분산 학습 적합성을 결정합니다.

| 접근 모드 | 공유      | 백엔드 예               | 분산 학습          |
| --------- | --------- | ----------------------- | ------------------ |
| **RWO**   | 단일 노드 | 블록(iSCSI 등)          | ❌(워커 1노드만)   |
| **RWX**   | 다중 노드 | **NFS**(csi-driver-nfs) | ✅(모든 워커 공유) |

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: training-shared
spec:
  accessModes: ["ReadWriteMany"] # ← 분산 학습 공유의 핵심
  storageClassName: nfs-csi # 앞서 구성한 NFS CSI StorageClass
  resources:
    requests:
      storage: 500Gi
---
# 파드 spec
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: training-shared
containers:
  - name: trainer
    volumeMounts:
      - name: data
        mountPath: /data # 데이터·체크포인트 공유 경로
```

### 장단점

| 장점                                      | 단점                                          |
| ----------------------------------------- | --------------------------------------------- |
| 재스케줄·재시작에도 **영속**              | RWO는 노드 간 공유 불가                       |
| **RWX(NFS)로 모든 워커가 같은 경로 공유** | NFS는 지연(latency) 있음, 소용량 랜덤 IO 약함 |
| K8s 네이티브, POSIX 파일시스템 의미       | 용량 계획·NFS 서버 HA 필요                    |
| 기존 프레임워크 코드가 경로만 보면 됨     |                                               |

### Ray/Kubeflow에서의 적합성

- **분산 학습의 공유 데이터셋·공유 체크포인트 경로**에 가장 자연스러움 → **RWX PVC(NFS)**.
- 코드 수정 없이 `/data`, `/checkpoints` 같은 일반 경로로 읽고 씀.

---

## 4. 방식 3 — S3 (객체 스토리지: AWS S3 / 온프레미스 MinIO)

### 개념·동작

객체 스토리지를 **SDK/라이브러리(권장)** 또는 **파일시스템 마운트**로 사용. 컴퓨팅과 완전히 분리.

**(A) SDK/라이브러리 직접 접근 — ML에 권장**

```yaml
# 자격증명 Secret
apiVersion: v1
kind: Secret
metadata: { name: s3-creds }
stringData:
  AWS_ACCESS_KEY_ID: "<key>"
  AWS_SECRET_ACCESS_KEY: "<secret>"
---
# 파드 env
envFrom:
  - secretRef: { name: s3-creds }
env:
  - name: AWS_ENDPOINT_URL # 온프레미스 MinIO 엔드포인트
    value: "http://minio.minio.svc:9000"
```

```python
# 코드(s3:// URI 직접 사용)
import ray
ds = ray.data.read_parquet("s3://bucket/dataset/")     # 입력
# ... 학습 ...
ds.write_parquet("s3://bucket/output/")                 # 출력
# 또는 boto3 / s3fs / pyarrow / 프레임워크 체크포인트 콜백
```

**(B) 파일시스템 마운트** — 앱이 경로만 받는 경우: s3fs-fuse, Mountpoint for S3, 또는 CSI S3 드라이버로 `s3://`를 디렉터리처럼 마운트(POSIX 의미 제한·성능 주의).

### 장단점

| 장점                                                          | 단점                                              |
| ------------------------------------------------------------- | ------------------------------------------------- |
| **사실상 무제한·내구성**, 컴퓨팅과 분리                       | **객체 의미**(랜덤 쓰기/append 불가, POSIX 아님)  |
| 노드/클러스터 무관 **어디서나 공유**                          | 소용량 랜덤 IO 지연, fuse 마운트는 성능·호환 주의 |
| 저비용, 크로스클러스터, **MLflow 아티팩트·Ray Data 네이티브** | 자격증명 관리 필요                                |
| 스트리밍 읽기에 강함                                          |                                                   |

### Ray/Kubeflow에서의 적합성

- **대용량 데이터셋, 모델 아티팩트, 체크포인트, MLflow 아티팩트 스토어**에 가장 널리 사용.
- Ray Data가 `s3://`를 네이티브로 스트리밍, Kubeflow 컴포넌트도 SDK로 입출력.
- 온프레미스에선 **MinIO**가 S3 호환 백엔드(앞서 LGTM/MLflow 구성과 동일 인프라 재사용).

---

## 5. Ray / Kubeflow에 주입하는 위치

### Ray (KubeRay)

`RayCluster`의 head/worker 파드 템플릿에 볼륨/마운트·env를 넣습니다.

```yaml
# RayCluster (요지)
spec:
  workerGroupSpecs:
    - template:
        spec:
          containers:
            - name: ray-worker
              volumeMounts: [{ name: data, mountPath: /data }] # PVC
              envFrom: [{ secretRef: { name: s3-creds } }] # S3
          volumes:
            - name: data
              persistentVolumeClaim: { claimName: training-shared }
```

> head와 worker **양쪽에 동일하게** 마운트해야 분산 작업이 같은 경로를 봅니다.

### Kubeflow

- **PyTorchJob/TFJob**: `spec.<...>ReplicaSpecs.Worker.template.spec`에 동일하게 volumes/volumeMounts/env.
- **KFP 컴포넌트**: 파이프라인에서 `kubernetes.use_pvc_as_volume()` 등 또는 컴포넌트 파드 스펙에 주입.

---

## 6. 비교표 & 선택 가이드

| 기준              | hostPath           | PVC(RWX/NFS)           | S3/MinIO                      |
| ----------------- | ------------------ | ---------------------- | ----------------------------- |
| 노드 간 공유      | ❌                 | ✅                     | ✅                            |
| 영속성            | 노드 종속          | ✅                     | ✅(최고)                      |
| 성능(대용량 순차) | 매우 빠름(로컬)    | 중간                   | 좋음(스트리밍)                |
| 소용량 랜덤 IO    | 빠름               | 보통                   | 약함                          |
| POSIX 파일 의미   | ✅                 | ✅                     | ✕(객체)                       |
| 분산 학습 데이터  | 부적합             | 적합                   | 적합                          |
| 코드 변경         | 없음               | 없음(경로)             | s3:// URI/SDK                 |
| 적합 용도         | 노드 로컬 스크래치 | 공유 데이터/체크포인트 | 대용량 데이터·아티팩트·MLflow |

### 권장 구성 패턴 (ML 학습)

- **대용량 원천 데이터셋·모델 아티팩트** → **S3/MinIO**(스트리밍·무제한·MLflow 연동).
- **워커 공유 작업 경로(공유 체크포인트, 중간 산출물)** → **RWX PVC(NFS)**.
- **노드 로컬 고속 스크래치/캐시** → **hostPath 또는 emptyDir(로컬 SSD/메모리)**.

```mermaid
flowchart LR
  s3["S3/MinIO<br/>(데이터셋·모델·MLflow)"] -->|스트리밍 읽기| pod["학습 파드(Ray/Kubeflow)"]
  pvc["RWX PVC(NFS)<br/>(공유 체크포인트)"] <--> pod
  pod -->|임시| local["hostPath/emptyDir<br/>(로컬 스크래치)"]
  pod -->|모델/체크포인트 영속| s3
```

---

## 7. 요약

- **hostPath**: 노드 로컬·고속이지만 **노드 종속·공유 불가·보안 위험** → 학습 데이터/모델용으로는 부적합, **로컬 스크래치 한정**.
- **PVC**: K8s 네이티브 영속 볼륨. **RWX(NFS)** 로 만들면 **모든 분산 워커가 같은 경로 공유** → 공유 데이터/체크포인트에 적합(RWO는 단일 노드라 분산 부적합).
- **S3/MinIO**: 컴퓨팅과 분리된 **무제한·내구성** 객체 스토리지. 대용량 데이터셋·모델 아티팩트·MLflow에 표준. SDK(`s3://`) 직접 접근 권장, 필요 시 fuse 마운트.
- **분산 학습의 분기점은 "노드 간 공유 가능 여부"** — hostPath ❌, RWX PVC ✅, S3 ✅.

> 한 줄 결론: 대용량 데이터·아티팩트는 **S3/MinIO**, 워커가 공유하는 경로는 **RWX PVC(NFS)**, 노드 로컬 임시는 **hostPath/emptyDir**로 나누고, Ray는 head/worker 템플릿에, Kubeflow는 ReplicaSpec/컴포넌트 파드 스펙에 동일하게 주입하면 됩니다.
