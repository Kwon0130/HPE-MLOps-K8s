# 모델 서빙 솔루션 비교 · KServe 심층(scale-to-zero) · MLOps 파이프라인 적합성

> 주요 모델 서빙 솔루션을 비교하고, **scale-to-zero를 이유로 KServe를 선택**하는 관점에서 그 이유·동작·장단점을 자세히 설명한 뒤, MLOps 파이프라인에 서빙을 추가할 때 어떤 솔루션이 유리한지 정리합니다.

---

## 1. 주요 모델 서빙 솔루션 개요

| 솔루션                 | 성격                           | 핵심 특징                                                                                                                                                                               |
| ---------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **KServe**             | K8s 네이티브 서빙 표준         | <cite index="10-1">CNCF Incubating, InferenceService CRD로 K8s 위 ML 서빙 표준화. 오토스케일링(Knative 기반 scale-to-zero), 카나리, 플러그형 런타임(vLLM/Triton/HuggingFace TGI)</cite> |
| **Seldon Core v2**     | K8s 엔터프라이즈 MLOps 서빙    | <cite index="10-1">다단계 추론 파이프라인 + 내장 드리프트 탐지, MLServer 기반</cite>. scale-to-zero는 KEDA로 구성                                                                       |
| **BentoML**            | 파이썬 개발자 친화 패키징·서빙 | <cite index="10-1">@bentoml.service 데코레이터로 작성, 로컬→프로덕션 K8s까지 가장 빠른 경로</cite>, 적응형 배칭                                                                         |
| **NVIDIA Triton**      | 고성능 GPU 추론 서버           | 다중 프레임워크, GPU 최적화. KServe/Seldon의 **런타임 백엔드**로도 자주 사용                                                                                                            |
| **TorchServe**         | PyTorch 전용                   | PyTorch 최적화(KServe 런타임으로도)                                                                                                                                                     |
| **TF Serving**         | TensorFlow 전용                | TF 네이티브                                                                                                                                                                             |
| **Ray Serve**          | 분산 서빙 라이브러리           | 파이썬·복합 그래프, Ray로 스케일아웃                                                                                                                                                    |
| **vLLM / TGI / llm-d** | LLM 전용 고처리량 서빙         | KServe 등의 런타임으로 결합                                                                                                                                                             |

### 비교표

| 항목              | KServe                       | Seldon Core v2                                           | BentoML               | Triton       | Ray Serve      |
| ----------------- | ---------------------------- | -------------------------------------------------------- | --------------------- | ------------ | -------------- |
| K8s 네이티브(CRD) | ✅ InferenceService          | ✅                                                       | △(BentoDeployment)    | △(서버)      | △(Ray 위)      |
| **Scale-to-zero** | ✅ **Knative 네이티브**      | △ KEDA로 구성                                            | △                     | ✕(자체엔 X)  | ✅(설정)       |
| 프레임워크 지원   | 광범위(플러그형)             | sklearn/XGB/TF 등, PyTorch는 Triton 경유                 | **모든 파이썬**       | 다중(GPU 강) | 모든 파이썬    |
| 추론 파이프라인   | Transformer/그래프           | **다단계·드리프트 내장**                                 | 파이썬 코드           | 앙상블       | 복합 그래프 강 |
| 표준 프로토콜     | v1/v2, **LLM은 OpenAI 호환** | v2                                                       | REST/gRPC             | KServe v2    | 자유           |
| 개발 편의         | CRD 선언형                   | CRD                                                      | **가장 쉬움(파이썬)** | 설정 위주    | 파이썬         |
| 라이선스          | OSS(CNCF)                    | source-available(BSL)로 변경된 것으로 알려짐 → 확인 필요 | OSS                   | OSS          | OSS            |

> 정리: <cite index="10-1">KServe는 Knative 네이티브 scale-to-zero로 CNCF 정렬이 가장 강하고, Seldon v2는 다단계 추론과 드리프트 탐지, BentoML은 파이썬 개발자의 로컬→프로덕션 최단 경로에 강함</cite>. 무엇을 만드느냐에 따라 갈립니다.

---

## 2. scale-to-zero 관점 비교 (선택의 핵심)

<cite index="14-1">Knative 기반 솔루션은 엔드포인트를 0으로 줄여 유휴 비용을 제거하고, CPU/메모리를 넘어 지연·RPS·GPU 사용률·큐 깊이 같은 커스텀 메트릭으로 스케일</cite>할 수 있습니다.

| 솔루션                       | scale-to-zero 방식                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| **KServe**                   | **Knative Serving 네이티브** — 트래픽 0이면 파드 0, 요청 오면 자동 기동                      |
| Seldon Core v2               | <cite index="10-1">KEDA ScaledObject를 MLServer가 노출하는 큐 깊이 메트릭에 걸어 구성</cite> |
| Ray Serve                    | 설정으로 가능                                                                                |
| Triton/TorchServe/TF Serving | 자체 기능 없음(앞단 오토스케일러 필요)                                                       |

> **KServe의 scale-to-zero가 "네이티브"** 라는 점이 핵심입니다. 별도 KEDA 메트릭 배선 없이 InferenceService에 `minReplicas: 0`만으로 동작합니다.

---

## 3. KServe 심층 — 왜 scale-to-zero인가, 어떻게 동작하나, 장단점

### 3.1 왜 scale-to-zero가 중요한가 (선택 이유)

- **유휴 비용 제거**: 트래픽이 없을 때 파드를 0으로 → CPU/특히 **GPU 비용**을 안 씀.
- **다수 모델 호스팅**: 저트래픽·간헐적 엔드포인트가 많을수록(예: dev/stg 모델, 사용 빈도 낮은 모델 다수) 절감 효과가 큼.
- 온프레미스에서도 **한정된 GPU를 활성 모델에만 할당**하는 효과.

### 3.2 어떻게 동작하나 (Knative)

```mermaid
flowchart LR
  req["요청"] --> act["Knative Activator"]
  act -->|파드 0이면| scaleup["오토스케일러가 파드 기동(cold start)"]
  scaleup --> pod["InferenceService 파드"]
  act -->|파드 있으면 바로| pod
  pod --> resp["응답"]
  idle["유휴 지속"] -->|트래픽 0| zero["파드 0으로 축소"]
```

- KServe `InferenceService`는 <cite index="16-1">Knative + Istio를 감싸 십여 종 모델 포맷을 즉시 서빙하고, LLM은 OpenAI 챗 컴플리션 API, 예측 ML은 v1 프로토콜(:predict)로 제공</cite>합니다.
- 트래픽이 0이면 파드를 0으로, 요청이 오면 Activator가 받아 파드를 기동한 뒤 전달합니다.

```yaml
# scale-to-zero 예시
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata: { name: my-model }
spec:
  predictor:
    minReplicas: 0 # ← scale-to-zero
    maxReplicas: 5
    scaleTarget: 10 # 동시성/큐 기반 스케일
    model:
      modelFormat: { name: mlflow }
      storageUri: "s3://mlflow/2/<run>/artifacts/model" # MLflow/MinIO 아티팩트
```

### 3.3 장점

| 분류        | 장점                                                                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 비용        | **네이티브 scale-to-zero**로 유휴 비용 제거(특히 GPU)                                                                                        |
| 표준        | <cite index="16-1">요청 배칭·오토스케일·트래픽 분할·모델 버저닝·프레임워크 통합 API를 직접 구축하면 수개월이 걸리는데 이를 CRD로 제공</cite> |
| 통합성      | CNCF 정렬, **CRD 선언형 → GitOps(ArgoCD)와 궁합 최고**                                                                                       |
| 런타임 유연 | <cite index="12-1">GPU엔 Triton, PyTorch엔 TorchServe 같은 고성능 런타임 활용</cite>, LLM엔 vLLM/TGI                                         |
| 카나리      | 트래픽 분할 기반 점진 배포                                                                                                                   |

### 3.4 단점

| 분류            | 단점                                                                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **콜드 스타트** | <cite index="12-1">Knative scale-to-zero는 콜드 스타트 지연(보통 2~5초)을 유발해 버스트성 워크로드엔 영향, 정상 트래픽엔 영향 적음</cite>. 대형 모델은 더 길 수 있음 |
| 운영 복잡도     | **Knative + Istio** 의존 → 설치·운영 학습 곡선                                                                                                                       |
| 정상 트래픽     | 트래픽이 꾸준하면 scale-to-zero 이점이 작고, 콜드 스타트만 부담될 수 있음                                                                                            |
| 초저지연        | 지연에 극도로 민감한 상시 서비스에는 min replicas ≥ 1이 나을 수 있음                                                                                                 |

> **트레이드오프 요약**: scale-to-zero는 **간헐적·다수 저트래픽 모델**에 최적(비용↓). **상시 고트래픽·초저지연**이면 콜드 스타트 때문에 오히려 `minReplicas≥1`이 유리. 두 유형을 **엔드포인트별로 다르게** 설정하는 것이 정석.

---

## 4. MLOps 파이프라인에 서빙을 추가한다면? — 유리한 솔루션

지금까지 구성한 스택(**RKE2 온프레미스 + GitLab/ArgoCD GitOps + MLflow + KubeRay + MinIO + kube-prometheus-stack + 멀티클러스터 + Keycloak RBAC**)을 고려하면 적합도는 다음과 같습니다.

| 후보           | MLOps 파이프라인 적합성                                                                                                                               |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **KServe** ⭐  | **CRD 선언형 → ArgoCD GitOps로 자연 배포**, MLflow `storageUri`로 모델 직접 로드, scale-to-zero로 비용↓, CNCF 정렬, 카나리. **현재 스택에 가장 부합** |
| Ray Serve      | 이미 KubeRay/Ray를 무겁게 쓰면 동일 런타임으로 통합 이점. 복합 추론 그래프에 강                                                                       |
| Seldon Core v2 | 다단계 추론·드리프트 탐지가 핵심 요구면 유리(라이선스 확인 필요)                                                                                      |
| BentoML        | 파이썬 개발자 주도·빠른 패키징이 우선이면. K8s 표준성·GitOps 정렬은 KServe가 우위                                                                     |

### 왜 이 파이프라인엔 KServe가 유리한가

1. **GitOps 정합**: 서빙이 `InferenceService` **CR(YAML)** 이라, 모델 버전을 Git에 write-back → **ArgoCD가 그대로 동기화**(앞서 설계한 "모델 CD" 고리와 정확히 맞물림).
2. **MLflow 연계**: `storageUri`로 MLflow/MinIO 아티팩트를 직접 로드 → 학습→등록→서빙이 끊김 없이 연결.
3. **scale-to-zero(원래 목적)**: 다수 모델·간헐 트래픽에서 GPU/CPU 비용 절감.
4. **관측성**: kube-prometheus-stack과 메트릭 연동, Knative 메트릭 기반 오토스케일.
5. **멀티클러스터**: 환경별 클러스터에 동일 CR로 선언적 배포(ApplicationSet과 결합).

> 보완: LLM을 서빙한다면 KServe + **vLLM/TGI 런타임**(OpenAI 호환 API), 복합 추론 그래프가 많으면 Ray Serve나 KServe Transformer를 검토.

```mermaid
flowchart LR
  ml["MLflow Registry<br/>(Production 모델)"] -->|모델 URI write-back| git["Git(서빙 manifest)"]
  git --> argo["ArgoCD"]
  argo --> ksvc["KServe InferenceService<br/>(minReplicas:0 = scale-to-zero)"]
  minio["MinIO(아티팩트)"] -.모델 로드.-> ksvc
  ksvc -.메트릭.-> prom["Prometheus"]
```

---

## 5. 요약

- **비교**: KServe(K8s 표준·Knative scale-to-zero), Seldon v2(다단계·드리프트), BentoML(파이썬 최단 경로), Triton(GPU 고성능, 보통 런타임), Ray Serve(분산), LLM은 vLLM/TGI.
- **scale-to-zero**: KServe만 **Knative 네이티브**(`minReplicas:0`). Seldon v2는 KEDA로 구성, Triton류는 자체 미지원.
- **KServe 선택 이유/장단점**: 장점은 네이티브 scale-to-zero·CRD 표준·GitOps/ MLflow 정합·런타임 유연. 단점은 **콜드 스타트(2~5초+)** 와 Knative+Istio 운영 복잡도 → 상시 고트래픽엔 `minReplicas≥1` 권장.
- **MLOps 파이프라인 적합**: 현재 GitLab/ArgoCD GitOps + MLflow + 멀티클러스터 스택엔 **KServe가 가장 유리**(InferenceService CR을 ArgoCD가 배포, MLflow 모델을 storageUri로 로드). 이미 Ray 중심이면 Ray Serve도 합리적.

> 한 줄 결론: scale-to-zero가 목적이면 KServe의 Knative 네이티브 방식이 가장 직접적이고, CRD 기반이라 지금의 GitOps·MLflow 파이프라인과도 가장 매�끄럽게 통합됩니다. 다만 콜드 스타트 트레이드오프를 이해하고 **엔드포인트 성격에 따라 `minReplicas`를 0 또는 ≥1로 구분**해 설계하세요.
