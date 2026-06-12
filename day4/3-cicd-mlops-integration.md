# GitLab + ArgoCD GitOps CI/CD에 MLflow·Airflow·Kubeflow·Ray 연동하기

> GitLab CI(빌드/검증) + ArgoCD(GitOps 배포) 위에, MLflow·Airflow·Kubeflow·Ray가 MLOps 기능으로 **어디서·어떻게 맞물리는지**를 CI/CD 파이프라인 관점에서, 연동 방식과 함께 정리합니다.

---

## 1. 핵심 개념 — "두 개의 파이프라인"이 만나는 지점

가장 많이 혼동하는 부분부터 정리합니다. 이 시스템에는 **성격이 다른 두 파이프라인**이 있고, MLflow/Airflow/Kubeflow/Ray는 그 사이에 배치됩니다.

| 파이프라인                              | 무엇을 하나                                               | 담당                                                        |
| --------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------- |
| **소프트웨어 CI/CD (GitOps)**           | 코드·이미지 빌드/검증, 클러스터에 **앱·플랫폼·서빙 배포** | GitLab CI + ArgoCD                                          |
| **ML 파이프라인 (Continuous Training)** | 데이터 준비 → 학습 → 평가 → 모델 등록을 **런타임 실행**   | Airflow/Kubeflow(오케스트레이션) + Ray(실행) + MLflow(추적) |

> 두 파이프라인은 **두 지점에서 만납니다.**
> ① GitOps가 **MLOps 플랫폼과 ML 파이프라인 정의·서빙을 배포**한다(아래로).
> ② ML 파이프라인이 만든 **모델이 승격되면 GitOps가 그 모델을 배포**한다(다시 위로).
> 이 두 번째 고리(MLflow Registry → Git → ArgoCD → 서빙)가 **"모델 CD"** 의 핵심입니다.

---

## 2. 전체 아키텍처

```mermaid
flowchart TB
  subgraph GIT["GitLab (Git = 단일 진실)"]
    appsrc["앱 소스 repo"]
    chartrepo["Helm chart / manifest repo"]
    dagrepo["Airflow DAG repo"]
  end
  ci["GitLab CI<br/>(빌드·검증·이미지)"]
  harbor["Harbor (이미지)"]
  argo["ArgoCD (GitOps 배포)"]

  subgraph CLUSTER["Kubernetes (RKE2)"]
    mlflow["MLflow (추적/레지스트리)"]
    airflow["Airflow (스케줄/오케스트레이션)"]
    kfp["Kubeflow Pipelines"]
    ray["KubeRay (RayJob/RayService)"]
    serve["서빙 (KServe / Ray Serve)"]
    mon["Prometheus/Loki"]
  end
  minio["S3/MinIO (데이터·아티팩트)"]

  appsrc --> ci --> harbor
  ci -->|manifest/모델버전 갱신| chartrepo
  chartrepo --> argo
  dagrepo -->|git-sync| airflow
  argo -->|배포| mlflow & airflow & kfp & ray & serve
  airflow -->|트리거| kfp & ray
  ray -->|로깅/등록| mlflow
  kfp -->|로깅/등록| mlflow
  mlflow <-->|아티팩트| minio
  mlflow -->|승격 모델 → Git write-back| chartrepo
  serve -->|모델 로드| minio
  mon -.드리프트.-> airflow
```

---

## 3. 연동 방식 (1) — GitOps가 "무엇을" 배포하나

ArgoCD는 Git의 Helm chart/manifest repo를 보고 다음을 배포합니다(모두 ArgoCD Application).

| 배포 대상              | 형태                                            | 비고                   |
| ---------------------- | ----------------------------------------------- | ---------------------- |
| **MLOps 플랫폼**       | MLflow/Airflow/Kubeflow/KubeRay **Helm 차트**   | 플랫폼 자체를 GitOps로 |
| **ML 파이프라인 정의** | KFP 파이프라인(IR YAML), Airflow DAG, RayJob CR | 코드/CR을 Git에 버전화 |
| **서빙 서비스**        | KServe `InferenceService` / Ray `RayService` CR | 모델 버전을 참조       |

예) MLflow를 ArgoCD Application으로:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: mlflow, namespace: argocd }
spec:
  project: platform
  source:
    repoURL: https://gitlab.example.com/platform/app-manifests.git
    path: charts/mlflow
    targetRevision: main
    helm: { valueFiles: ["values-prod.yaml"] }
  destination: { server: https://kubernetes.default.svc, namespace: mlflow }
  syncPolicy: { automated: { prune: true, selfHeal: true } }
```

> 즉 **MLOps 도구 4종과 서빙·파이프라인 정의가 전부 GitOps 관리 대상**이 됩니다(Day1 설치 + Day2 변경 모두 Git으로).

---

## 4. 연동 방식 (2) — 각 도구별 구체적 연동

### 4.1 MLflow 연동 — 추적·레지스트리 + 모델 CD의 다리

- **학습 파드에 추적 엔드포인트 주입**(Ray/Kubeflow 파드 env):
  ```yaml
  env:
    - { name: MLFLOW_TRACKING_URI, value: "http://mlflow.mlflow.svc:5000" }
    - { name: MLFLOW_S3_ENDPOINT_URL, value: "http://minio.minio.svc:9000" }
    - {
        name: AWS_ACCESS_KEY_ID,
        valueFrom: { secretKeyRef: { name: s3-creds, key: ak } },
      }
  ```
- 학습 코드가 `mlflow.log_*`, `mlflow.<fw>.log_model`, `register_model`로 기록·등록. 아티팩트는 **MinIO**.
- **모델 CD의 다리**: Registry에서 모델이 "Production"으로 승격되면 그 버전/URI를 **서빙 manifest(Git)에 반영** → ArgoCD가 서빙 재배포(4.5).

### 4.2 Airflow 연동 — DAG를 git-sync로

- Airflow는 **git-sync 사이드카**로 DAG repo를 직접 pull → DAG 변경은 git push만으로 반영(그 자체가 pull형 GitOps).
  ```yaml
  # airflow Helm values
  dags:
    gitSync:
      enabled: true
      repo: https://gitlab.example.com/platform/airflow-dags.git
      branch: main
      subPath: dags
      credentialsSecret: git-credentials
  ```
- DAG의 태스크가 **Kubeflow 파이프라인/Ray 잡을 트리거**(KubernetesPodOperator, KFP/Ray API 호출). 스케줄·드리프트 이벤트로 재학습 시작.

### 4.3 Kubeflow 연동 — CI에서 compile, Git/CR로 배포·실행

- **CI에서 파이프라인 컴파일**(GitLab CI 잡):
  ```yaml
  kfp-compile:
    script:
      - kfp dsl compile --py pipeline.py --output pipeline.yaml
      # (GitOps) IR YAML을 manifest repo에 커밋 → ArgoCD가 등록 리소스로 관리
      # 또는 직접 실행:
      - kfp run create --experiment train --pipeline-package-path pipeline.yaml
  ```
- 분산 학습/서빙은 `PyTorchJob`/`InferenceService` 같은 **CR을 Git에 두고 ArgoCD가 적용**.

### 4.4 Ray 연동 — KubeRay CR + 이미지

- 앞서 만든 **Ray 이미지**(GitLab CI → Harbor)를 사용.
- 배치 학습은 **RayJob CR**, 온라인 서빙은 **RayService CR**을 Git에 두고 ArgoCD가 배포:
  ```yaml
  apiVersion: ray.io/v1
  kind: RayJob
  metadata: { name: train-job }
  spec:
    entrypoint: "python train.py" # MLflow로 로깅
    rayClusterSpec: { headGroupSpec: { ... }, workerGroupSpecs: [{ ... }] }
  ```
- Airflow/Kubeflow가 "지금 학습하라"고 하면 RayJob을 생성(또는 `ray job submit`)해 분산 실행.

### 4.5 모델 승격 → 서빙 배포 (모델 CD의 완성)

평가 게이트를 통과한 모델을 **Git에 반영해 ArgoCD가 서빙을 재배포**합니다(가장 GitOps다운 방식).

```bash
# CT 파이프라인 마지막 단계(또는 CI 잡)에서 write-back
yq -i ".model.storageUri = strenv(MODEL_URI)" charts/serving/values-prod.yaml
git commit -am "promote: model $MODEL_VERSION [skip ci]" && git push
# → ArgoCD가 InferenceService/RayService 변경 감지 → 서빙 재배포
```

```yaml
# KServe InferenceService (Git, MLflow/MinIO 아티팩트 참조)
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata: { name: my-model }
spec:
  predictor:
    model:
      modelFormat: { name: mlflow }
      storageUri: "s3://mlflow/2/<run-id>/artifacts/model"
```

> 대안: MLflow 승격 이벤트를 **webhook/Argo Events**로 받아 GitLab 파이프라인을 트리거해 write-back. 어느 쪽이든 **"모델 버전이 Git에 기록되고 ArgoCD가 배포"** 가 핵심.

---

## 5. CI/CD 파이프라인 관점의 엔드투엔드 흐름

```mermaid
sequenceDiagram
    participant Dev as 개발자
    participant CI as GitLab CI
    participant H as Harbor
    participant G as Git(manifest)
    participant A as ArgoCD
    participant O as Airflow/Kubeflow
    participant R as Ray
    participant M as MLflow
    participant S as 서빙(KServe/RaySvc)

    Dev->>CI: 코드 push
    CI->>H: 이미지 빌드·push (학습/서빙)
    CI->>G: 매니페스트/파이프라인 정의 갱신
    G->>A: ArgoCD sync (플랫폼/파이프라인/CR 배포)
    Note over O: (스케줄/데이터/드리프트로 트리거)
    O->>R: 분산 학습 실행(RayJob)
    R->>M: 파라미터·메트릭·모델 로깅·등록
    M->>M: 평가 게이트 → "Production" 승격
    M->>G: 모델 버전/URI write-back
    G->>A: ArgoCD sync (서빙 재배포)
    A->>S: 새 모델 배포
```

**두 개의 GitOps 고리**가 보입니다: ① 코드/플랫폼 배포 고리(CI→Git→ArgoCD), ② 모델 배포 고리(MLflow 승격→Git→ArgoCD). Airflow/Kubeflow/Ray/MLflow는 그 사이의 **런타임 학습·기록**을 담당합니다.

---

## 6. 연동(트리거) 방식 요약

| From → To                 | 연동 방식                                            |
| ------------------------- | ---------------------------------------------------- |
| GitLab CI → Harbor        | docker/kaniko build & push                           |
| GitLab CI → Git(manifest) | yq + git push(이미지/모델 버전 갱신)                 |
| Git → ArgoCD              | ArgoCD가 pull·sync(플랫폼·CR·서빙)                   |
| Git(DAG) → Airflow        | **git-sync 사이드카**                                |
| Airflow → Kubeflow/Ray    | KubernetesPodOperator / KFP·Ray API / RayJob CR 생성 |
| GitLab CI → Kubeflow      | `kfp` CLI(compile/run)                               |
| GitLab CI → Ray           | `ray job submit` 또는 RayJob CR 커밋                 |
| Ray/Kubeflow → MLflow     | `MLFLOW_TRACKING_URI` env + SDK 로깅/등록            |
| MLflow ↔ MinIO            | 아티팩트 스토어(S3 API)                              |
| MLflow(승격) → Git        | write-back(또는 webhook/Argo Events)                 |
| 모니터링 → Airflow        | 드리프트 알림으로 재학습 트리거                      |

---

## 7. 연동 시 고려사항

- **자격증명**: MLflow/MinIO/Harbor/GitLab/ArgoCD 토큰을 Secret으로(평문 Git 금지 → SOPS/ESO). 학습 파드에 S3·MLflow env 주입.
- **인증 일원화**: GitLab·ArgoCD·(가능하면 MLflow/Kubeflow 대시보드)를 **Keycloak SSO**로 통합, 배포 권한은 그룹→ArgoCD RBAC(앞 설계).
- **데이터 평면**: 대용량 데이터·아티팩트=MinIO(S3), 워커 공유 경로=RWX PVC(NFS)(앞 스토리지 문서).
- **관측성**: 학습 잡·서빙을 kube-prometheus-stack/Loki로 모니터링, MLflow로 메트릭 추적 — 드리프트가 재학습 고리를 닫음.
- **GitOps 순수성**: 모델/이미지 버전은 **Git에 고정**해 감사·롤백 보장(운영은 고정 태그 + MR 게이트).

---

## 8. 요약

- **두 파이프라인**: GitLab CI+ArgoCD(소프트웨어/플랫폼/모델 **배포**) ↔ Airflow/Kubeflow/Ray/MLflow(ML **런타임 학습·기록**). 둘은 ① 플랫폼/파이프라인/서빙 배포와 ② 모델 승격 배포에서 만남.
- **GitOps가 배포**: MLflow/Airflow/Kubeflow/KubeRay 플랫폼 + KFP 파이프라인/Airflow DAG/RayJob/InferenceService CR + 서빙 — 전부 Git→ArgoCD.
- **도구별 연동**: MLflow=env 주입+레지스트리+모델 CD 다리, Airflow=git-sync DAG+트리거, Kubeflow=`kfp` compile/CR, Ray=KubeRay CR/`ray job submit`.
- **모델 CD 핵심**: MLflow 승격 → 모델 버전 **Git write-back** → ArgoCD가 서빙(KServe/Ray Serve) 재배포.

> 한 줄 결론: GitLab+ArgoCD는 "코드·플랫폼·모델을 Git 기반으로 배포"하는 골격이고, MLflow·Airflow·Kubeflow·Ray는 그 위에서 "학습을 오케스트레이션·실행·기록"하는 기능들로 얹힙니다. 두 세계는 **Git(매니페스트/모델 버전)** 을 공통 진실로 삼아 ArgoCD가 동기화함으로써 하나의 MLOps CI/CD로 통합됩니다.
