# MLflow · Airflow · Kubeflow · Ray — 기능 · 활용 영역 · 사용법 · MLOps 구성

> 네 도구를 각각 "무슨 기능을 가지고, 어디에 쓰며, 어떻게 사용하고, MLOps 시스템에서 어떻게 구성되는지" 설명하고, 마지막에 **이들이 서로 경쟁이 아니라 서로 다른 계층을 담당**한다는 통합 관점을 정리합니다.

---

## 0. 먼저 큰 그림 — 네 도구는 "다른 계층"이다

이들을 "다 워크플로를 돌리니 비슷한 것"으로 묶으면 안 됩니다. <cite index="7-1">Airflow·Kubeflow·Ray·Temporal은 모두 단계를 오케스트레이션하지만 스택의 완전히 다른 계층에 위치하며 서로 다른 문제를 해결</cite>합니다. <cite index="5-1">MLflow는 실험·모델의 기억 장치, Airflow는 워크플로 오케스트레이션 엔진, Kubeflow는 쿠버네티스 위의 엔드투엔드 ML 플랫폼으로 ML 라이프사이클의 서로 다른 측면을 담당하며, 경쟁자가 아니라 함께 통합해 쓰는 것</cite>이 핵심입니다.

```mermaid
flowchart TD
  A["① 스케줄러/트리거<br/>Airflow — 언제 무엇을 실행"]
  K["② ML 파이프라인 정의<br/>Kubeflow Pipelines — K8s 네이티브 단계"]
  R["③ 분산 컴퓨팅 엔진<br/>Ray — 대규모 학습/튜닝/서빙 실행"]
  M["④ 추적·레지스트리<br/>MLflow — 실험/모델 기록·버전"]
  A --> K --> R
  R -.기록.-> M
  K -.기록.-> M
```

| 도구         | 한 줄 역할                        | 계층                    |
| ------------ | --------------------------------- | ----------------------- |
| **Airflow**  | 워크플로 스케줄러/오케스트레이터  | 언제·무엇을(trigger)    |
| **Kubeflow** | K8s 네이티브 엔드투엔드 ML 플랫폼 | ML 파이프라인·학습·서빙 |
| **Ray**      | 분산 컴퓨팅 엔진                  | 실제 대규모 실행        |
| **MLflow**   | 실험 추적·모델 레지스트리         | 기록·버전·거버넌스      |

---

## 1. MLflow — 실험 추적과 모델 라이프사이클

### 기능

- **Tracking**: 파라미터·메트릭·아티팩트·코드 버전을 run 단위로 기록.
- **Model Registry**: 모델 버전 관리, 스테이지(Staging/Production) 전이, 승인 흐름.
- **Models**: 프레임워크 중립 패키징(flavor)으로 저장·서빙.
- **Projects**: 재현 가능한 실행 정의.
- **GenAI(3.x)**: <cite index="2-1">MLflow 3는 프롬프트 엔지니어링·에이전트 트레이싱·GenAI 평가를 네이티브 지원해 LLMOps의 선두로 부상</cite>. <cite index="7-1">단, MLflow Recipes는 MLflow 3(2025년 6월)에서 완전히 제거</cite>되었습니다.

### 활용 영역

실험 비교·재현, 모델 버전/승격 관리, 모델 패키징·서빙, 그리고 LLM/에이전트 평가·트레이싱.

### 사용법(요지)

```python
import mlflow
mlflow.set_tracking_uri("http://mlflow.example.com")
with mlflow.start_run():
    mlflow.log_param("lr", 0.01)
    mlflow.log_metric("accuracy", 0.93)
    mlflow.sklearn.log_model(model, "model")
# 레지스트리 등록·승격
mlflow.register_model("runs:/<run_id>/model", "ray-app")
```

- 백엔드: 메타데이터 DB(PostgreSQL) + 아티팩트 스토어(S3/**MinIO**) 구성.

### MLOps 구성에서의 위치

**기록·거버넌스 계층.** 학습(Ray/Kubeflow)이 MLflow에 메트릭·모델을 로깅하고, Registry의 "Production" 모델이 서빙·CD의 입력이 됩니다.

---

## 2. Apache Airflow — 워크플로 오케스트레이션

### 기능

- **DAG(파이썬 코드)** 로 워크플로 정의, **스케줄링(cron/트리거)**, 재시도·백필, 모니터링 UI.
- 수많은 **Operator/Provider**(AWS/GCP/Azure/Databricks/K8s 등).
- <cite index="1-1">Airflow 3.0(2025)은 Task Execution API/Task SDK 등 아키텍처 변경으로 멀티 환경 실행 지원을 확장</cite>했고, <cite index="7-1">전면적 DAG 버저닝을 갖춘 데이터 파이프라인 스케줄러로 ETL 업계 표준이며 분산 컴퓨팅용으로 설계된 것은 아님</cite>.

### 활용 영역

ETL/ELT, 데이터 파이프라인, **스케줄·이벤트 기반 모델 재학습**, 멀티 단계 배치 잡 오케스트레이션. (자체가 분산 연산을 하진 않고 **다른 시스템을 트리거·조율**)

### 사용법(요지)

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

with DAG("retrain", schedule="@daily", start_date=datetime(2026,1,1)) as dag:
    prep   = PythonOperator(task_id="prep",  python_callable=prepare_data)
    train  = PythonOperator(task_id="train", python_callable=submit_ray_job)  # Ray/Kubeflow 트리거
    prep >> train
```

- K8s에서는 Helm 배포 + KubernetesExecutor(작업을 파드로 실행) 권장.

### MLOps 구성에서의 위치

**최상위 스케줄러.** "매일/데이터 도착 시" 데이터 준비 → 학습 잡(Ray/Kubeflow) 트리거 → 평가 게이트 → 재학습을 시간/이벤트 기반으로 조율.

---

## 3. Kubeflow — 쿠버네티스 네이티브 엔드투엔드 ML 플랫폼

### 기능 (구성요소)

| 컴포넌트                 | 역할                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **Pipelines(KFP v2)**    | <cite index="7-1">컴파일 타임 타입 체크(IR YAML)를 갖춘 컨테이너화된 ML DAG</cite> |
| **Katib**                | 하이퍼파라미터 튜닝/AutoML                                                         |
| **Training Operator**    | 분산 학습 잡(PyTorchJob/TFJob/XGBoostJob CRD)                                      |
| **KServe**               | 모델 서빙(InferenceService CRD)                                                    |
| **Notebooks / Profiles** | 노트북 환경, 멀티테넌시                                                            |

<cite index="2-1">Kubeflow 1.10은 LLM 파인튜닝 기능을 추가</cite>했습니다.

### 활용 영역

<cite index="2-1">이미 쿠버네티스 위에서 인프라 전반을 통제하며 확장 가능한 컨테이너화된 ML 파이프라인이 필요한 조직</cite>. K8s 네이티브 파이프라인·분산 학습·HPO·서빙·멀티테넌트 ML 플랫폼.

### 사용법(요지)

```python
from kfp import dsl
@dsl.component
def train(data: str) -> str: ...
@dsl.pipeline(name="train-pipeline")
def pipe(): train(data="s3://...")
# 컴파일(IR YAML) 후 KFP에 제출
```

- 분산 학습은 `PyTorchJob`, 서빙은 `InferenceService` 같은 **CRD**로 선언.

### MLOps 구성에서의 위치

**K8s 네이티브 ML 실행·파이프라인·서빙 계층.** 클러스터 위에서 파이프라인·분산 학습·HPO·서빙을 수행. (앞서 구성한 RKE2 위에 올리기 적합)

---

## 4. Ray — 분산 컴퓨팅 엔진

### 기능 (라이브러리)

| 컴포넌트      | 역할                             |
| ------------- | -------------------------------- |
| **Ray Core**  | tasks/actors 기반 분산 실행 원시 |
| **Ray Train** | 분산 학습                        |
| **Ray Tune**  | 대규모 HPO                       |
| **Ray Serve** | 온라인 추론/모델 서빙            |
| **Ray Data**  | 분산 데이터 처리                 |
| **RLlib**     | 강화학습                         |

<cite index="7-1">Ray 2.x는 분산 파이썬 실행 엔진으로, OpenAI가 ChatGPT 학습에 사용</cite>합니다.

### 활용 영역

파이썬/ML 워크로드의 **수평 확장** — 분산 학습, 대규모 HPO, 배치 추론, 분산 데이터, 모델 서빙, **LLM 학습/추론**.

### 사용법(요지)

```python
import ray
ray.init()
@ray.remote
def f(x): return x * x
print(ray.get([f.remote(i) for i in range(4)]))
# Ray Train: TorchTrainer, Ray Tune: tune.Tuner, Ray Serve: @serve.deployment
```

- K8s에서는 **KubeRay**의 `RayCluster`/`RayJob`/`RayService` CRD로 운영(앞서 만든 Ray 이미지가 여기에 투입).

### MLOps 구성에서의 위치

**분산 컴퓨팅 실행 계층.** Airflow/Kubeflow가 "실행하라"고 하면, 실제 무거운 학습·튜닝·서빙을 Ray가 스케일아웃해 수행하고 결과를 MLflow에 기록.

---

## 5. MLOps 시스템에서의 통합 구성

<cite index="3-1">MLflow·Kubeflow·Airflow의 결합은 각 도구의 특화된 강점을 살려 best-of-breed 플랫폼을 구성하는 "컴포저블 MLOps" 철학의 정점이지만, 그 유연성과 통제력은 상당한 플랫폼 엔지니어링 투자와 깊은 기술 전문성을 요구</cite>합니다. 여기에 분산 실행을 위한 Ray를 더하면 전형적 구성은 다음과 같습니다.

```mermaid
flowchart LR
  air["Airflow<br/>(스케줄/트리거)"] --> kfp["Kubeflow Pipeline<br/>(데이터 준비→학습→평가)"]
  kfp --> ray["Ray<br/>(분산 학습·HPO)"]
  ray --> ml["MLflow<br/>(메트릭·모델 로깅·레지스트리)"]
  ml --> serve["서빙<br/>(KServe / Ray Serve)"]
  serve --> mon["모니터링<br/>(Prometheus/Evidently)"]
  mon -.드리프트 감지.-> air
```

**전형적 흐름**: Airflow가 스케줄/데이터 도착으로 트리거 → Kubeflow 파이프라인이 데이터 준비·학습 단계를 정의·실행 → 무거운 분산 학습/HPO는 Ray가 수행 → 파라미터·모델은 MLflow에 기록·등록 → Production 모델을 KServe 또는 Ray Serve로 서빙 → Prometheus/Evidently로 모니터링 → 드리프트 시 Airflow가 재학습을 다시 트리거.

### 기능이 겹치는 부분(선택 기준)

| 기능           | 겹치는 도구                   | 선택 기준                                               |
| -------------- | ----------------------------- | ------------------------------------------------------- |
| 오케스트레이션 | Airflow vs Kubeflow Pipelines | 범용 스케줄/ETL=Airflow, K8s 네이티브 ML 파이프라인=KFP |
| HPO            | Ray Tune vs Katib             | 파이썬 분산 친화=Ray Tune, K8s CRD 선언형=Katib         |
| 서빙           | Ray Serve vs KServe           | 파이썬/복합 그래프=Ray Serve, K8s 표준 추론 CRD=KServe  |
| 추적           | MLflow(독보적)                | 사실상 표준                                             |

> 겹친다고 중복이 아니라, **계층/운영 취향에 맞춰 조합**하는 것이 컴포저블 MLOps입니다.

### 온프레미스(RKE2) 구성 팁

- MLflow 아티팩트는 **MinIO**, 메타DB는 PostgreSQL.
- Ray는 **KubeRay**, 분산 학습/서빙 CRD로 RKE2 위에 배치.
- 전부 **ArgoCD GitOps**로 배포하고 **kube-prometheus-stack/Loki**로 관측(앞서 구성한 스택과 결합).

---

## 6. 요약

| 도구         | 기능                                      | 활용                                      | MLOps 위치       |
| ------------ | ----------------------------------------- | ----------------------------------------- | ---------------- |
| **MLflow**   | 실험 추적·모델 레지스트리·(3.x)GenAI 평가 | 실험 비교·모델 버전/승격·LLM 평가         | 기록·거버넌스    |
| **Airflow**  | DAG 스케줄·오케스트레이션·(3.x)DAG 버저닝 | ETL·재학습 스케줄·멀티단계 조율           | 최상위 스케줄러  |
| **Kubeflow** | Pipelines/Katib/Training Operator/KServe  | K8s 네이티브 파이프라인·분산학습·HPO·서빙 | K8s ML 플랫폼    |
| **Ray**      | Core/Train/Tune/Serve/Data                | 분산 학습·HPO·배치추론·LLM·서빙           | 분산 컴퓨팅 엔진 |

> 한 줄 결론: **Airflow가 "언제"를, Kubeflow가 "K8s 위 ML 파이프라인 구조"를, Ray가 "대규모 실제 실행"을, MLflow가 "기록·모델 거버넌스"를** 담당합니다. 경쟁 도구가 아니라 계층이 다른 보완재이며, RKE2 온프레미스에서는 KubeRay·MinIO·ArgoCD·Prometheus와 결합해 컴포저블 MLOps 플랫폼으로 구성합니다.
