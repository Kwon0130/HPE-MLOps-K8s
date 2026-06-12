# MLOps의 고질병: 파이썬 패키지·버전 문제와 해결 전략

> MLOps 파이프라인 운영에서 항상 발목을 잡는 **파이썬 패키지/라이브러리 버전 문제**가 왜 특히 심각한지 짚고, 계층적 해결 방안과 대안(도구·패턴)을 정리합니다.

---

## 1. 왜 파이썬 버전 문제가 MLOps에서 특히 치명적인가

일반 앱보다 ML에서 이 문제가 훨씬 심한 데에는 구조적 이유가 있습니다.

| 원인                               | 설명                                                                                                                                      |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **깊고 무거운 의존성 트리**        | numpy·scipy·pandas·sklearn·torch·tf·transformers… 전이 의존성이 많아 **다이아몬드 충돌**(서로 다른 버전 요구)이 잦음                      |
| **재현성 붕괴**                    | 핀을 안 박은 `requirements.txt`는 오늘과 6개월 뒤의 `pip install` 결과가 다름 → 비결정적                                                  |
| **train/serve skew** ⭐            | 학습 환경과 서빙 환경의 버전이 다르면, pickle/joblib로 저장한 모델이 **로드 실패하거나 예측이 조용히 달라짐** (sklearn/numpy 버전에 민감) |
| **CUDA/시스템 라이브러리 결합** ⭐ | torch/tf는 특정 CUDA/cuDNN·드라이버에 묶임. **파이썬 패키지 핀만으로는 부족** — 시스템 레벨까지 고정해야 함                               |
| **다단계 파이프라인**              | 데이터준비·학습·튜닝·서빙·배치추론이 각기 다른 환경 → 일관성 유지가 어려움                                                                |
| **시간에 따른 드리프트**           | 베이스 이미지·전이 의존성이 갱신되며 "어제는 됐는데 오늘 깨짐"                                                                            |

> 가장 MLOps다운 두 통점은 **① train/serve skew(저장 모델 호환성)** 와 **② CUDA/시스템 레벨 결합**입니다. 이 둘은 "파이썬 패키지만 핀"으로는 해결되지 않습니다.

```mermaid
flowchart LR
  subgraph T["학습 환경"]
    t1["sklearn 1.3 / numpy 1.26<br/>CUDA 12.1"]
  end
  subgraph S["서빙 환경"]
    s1["sklearn 1.5 / numpy 2.0<br/>CUDA 12.4"]
  end
  model["pickled model"] --> s1
  t1 --> model
  s1 -.로드 실패 / 예측 불일치.-> bug["train/serve skew 버그"]
```

---

## 2. 해결 전략 (계층적으로 쌓는다)

핵심 원칙: **"핀 고정 → 시스템까지 락 → 컨테이너로 봉인 → 모델 포맷/환경 캡처 → 단계별 격리 → 거버넌스 → CI 검증"** 을 겹겹이 적용합니다.

### 2.1 (기반) 핀 고정 + 락파일 — 절대 원칙

<cite index="18-1">requirements.txt(pip-compile)든 poetry.lock이든 uv.lock이든 항상 락파일을 쓰고 커밋하세요. 재현 가능한 빌드를 보장하는 유일한 방법이며, 직접 의존성과 전이 의존성을 분리</cite>합니다.

- 직접 의존성은 `pyproject.toml`에, **해결된 전체 그래프는 락파일**(해시 포함)에.
- <cite index="17-1">2026년 파이썬 도구는 Conda·uv·pixi 셋이 대화를 지배</cite>합니다.

### 2.2 (시스템/CUDA 레벨) uv vs pixi/conda — 가장 중요한 갈림길

여기서 도구 선택이 결정됩니다.

| 도구                         | 락 범위                                                                                                                                        | 적합                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **uv** (Astral, Rust)        | <cite index="23-1">uv.lock은 **파이썬 패키지만** 핀(그 아래 컴파일된 시스템 라이브러리는 추적하지 않음)</cite>                                 | **순수 PyPI** 프로젝트, 빠른 CI       |
| **pixi** (conda-forge+PyPI)  | <cite index="23-1">pixi.lock은 파이썬 패키지 + 그 아래 **컴파일 시스템 라이브러리(GDAL/CUDA 등)까지 핀**</cite>                                | **CUDA/컴파일 의존성**이 있는 ML/과학 |
| **conda+mamba / micromamba** | <cite index="20-1">environment.yml은 락파일이 아니라 스펙(재해결 시 버전 드리프트) → 실제 재현성은 **conda-lock** 으로 플랫폼별 락 생성</cite> | 레거시 conda 자산                     |

- <cite index="22-1">pixi에서는 CUDA 런타임·cuDNN·시스템 라이브러리가 conda 패키지로 솔버에 의해 자동 해결(예: `pixi add pytorch-gpu`)되며, uv.lock이 파이썬 의존성만 정밀히 잡는 것과 달리 C 컴파일러·CUDA·OpenSSL 빌드 등은 추적되지 않음</cite>.
- 결론: **GPU/컴파일 라이브러리가 끼면 pixi(또는 conda+conda-lock), 순수 PyPI면 uv.**

```
순수 PyPI(HTTP 호출/경량 ML)?  → uv  (uv lock / uv sync — 빠르고 단순)
CUDA·GDAL·컴파일 시스템 라이브러리 필요?  → pixi (또는 conda + conda-lock)
기존 Poetry가 잘 돌고 있음?  → 유지 가능(필요 시 uv로 이전)
```

### 2.3 (봉인) 컨테이너화 — "이미지가 곧 환경"

- 락된 의존성을 **이미지에 구워** 재현성을 고정. **베이스 이미지는 `:latest`가 아니라 digest로 핀**.
- **학습과 서빙이 같은 베이스/락을 공유**해 train/serve skew를 원천 차단.
- <cite index="21-1">컨테이너 안에서 CUDA 접근(GPU passthrough)은 nvidia-docker와 드라이버별 설정이 필요</cite>하므로, 노드의 GPU 드라이버 ↔ 이미지의 CUDA 버전 정합도 함께 관리.
- <cite index="24-1">uv는 `uv lock`/`uv sync`로 로컬·스테이징·프로덕션이 동일 버전을 쓰도록 보장하고 Docker 이미지를 빌드</cite>하는 흐름이 MLOps에 잘 맞습니다.

### 2.4 (모델 포맷) 직렬화를 버전에 덜 민감하게

pickle/joblib는 라이브러리 버전에 취약합니다. 대안:

- **ONNX**: 학습 프레임워크 무관하게 export → ONNX Runtime으로 서빙(프레임워크 버전 결합 해소).
- **TorchScript / TF SavedModel / Safetensors(가중치)**: 각 프레임워크의 안정적 포맷.
  > 가능하면 raw pickle 대신 **ONNX/SavedModel**로 서빙해 학습 라이브러리 버전 의존을 줄입니다.

### 2.5 (환경 캡처) MLflow로 모델과 환경을 함께 기록

- `mlflow.<fw>.log_model`은 모델과 함께 **`requirements.txt`/`conda.yaml`/`python_env.yaml`** 을 기록합니다.
- 서빙 시 그 환경을 그대로 재구성하거나 `mlflow models build-docker`로 컨테이너화 → **학습 때의 환경을 서빙에 복제**해 skew 해소.

### 2.6 (격리) 파이프라인 단계별로 환경 분리

전역 단일 환경에 모든 의존성을 욱여넣지 말고, **단계마다 자기 환경(컨테이너)** 으로 격리합니다.

| 도구                   | 격리 방식                                             |
| ---------------------- | ----------------------------------------------------- |
| **Kubeflow Pipelines** | 컴포넌트가 **각자 컨테이너** (설계상 격리)            |
| **Airflow**            | KubernetesPodOperator로 태스크별 이미지               |
| **Ray**                | `runtime_env`로 **잡/태스크별 pip·conda 의존성** 지정 |

```python
# Ray: 작업 단위로 의존성 격리
ray.init(runtime_env={"pip": ["torch==2.4.0", "transformers==4.44.0"]})
```

### 2.7 (거버넌스) 사내 레지스트리·자동 갱신·스캔

- **Nexus proxy**(앞서 구성)로 승인된 버전을 **캐시·핀**하고 업스트림 소실/변경 위험 차단, 폐쇄망 대응.
- **Renovate/Dependabot**로 의존성 갱신을 PR로 **통제된 방식**으로.
- **SBOM 생성 + 취약점 스캔**(Trivy 등)으로 공급망 가시성.

### 2.8 (검증) CI 게이트 — 배포 전에 깨짐을 잡는다

- CI에서 **이미지 빌드 → 모델 로드 → 스모크 추론 테스트**를 돌려, 버전 불일치로 인한 로드 실패/예측 변화를 **배포 전에** 차단.
- 락파일 변경 시 재현 테스트, 골든 입력에 대한 출력 비교(회귀 테스트).

---

## 3. 권장 "골든 패스"

```mermaid
flowchart LR
  lock["① 의존성 락<br/>(uv / pixi / conda-lock)"] --> img["② 컨테이너 봉인<br/>(base digest 핀, train=serve)"]
  img --> capture["③ MLflow 환경 캡처<br/>(requirements/conda)"]
  capture --> fmt["④ 모델 포맷<br/>(ONNX/SavedModel 선호)"]
  fmt --> ci["⑤ CI 스모크 테스트<br/>(로드+추론)"]
  ci --> deploy["⑥ GitOps 배포<br/>(동일 환경 서빙)"]
```

1. **락**: CUDA 있으면 pixi(또는 conda-lock), 순수 PyPI면 uv → 락파일 커밋.
2. **봉인**: digest 핀 베이스로 이미지화, **학습·서빙 동일 베이스**.
3. **캡처**: MLflow로 모델+환경 기록.
4. **포맷**: 가능하면 ONNX/SavedModel.
5. **검증**: CI에서 모델 로드+스모크 추론.
6. **배포**: GitOps로 동일 환경 서빙(앞서 구성한 KServe 등).

---

## 4. 도구 선택 가이드 (요약)

| 상황                              | 권장                                                   |
| --------------------------------- | ------------------------------------------------------ |
| 순수 PyPI·경량·빠른 CI            | **uv** (`uv lock`/`uv sync`)                           |
| CUDA/GPU·컴파일 시스템 라이브러리 | **pixi** (CUDA·cuDNN까지 락) 또는 conda+**conda-lock** |
| 다중 환경(cpu/cuda/dev) 한 파일   | **pixi**(pixi.toml 멀티 환경)                          |
| 기존 Poetry 안정 운영             | 유지(필요 시 uv 이전)                                  |
| 레거시 conda 자산                 | conda+mamba/micromamba + **conda-lock**                |

> 핵심: **uv는 빠르고 단순하지만 시스템/CUDA를 락하지 못한다**는 한계를 이해하고, GPU 학습엔 pixi/conda 계열을 쓰는 것이 MLOps의 현실적 정답입니다. 그리고 어떤 도구든 **최종 봉인은 컨테이너**입니다.

---

## 5. 요약

- **문제의 본질**: 깊은 의존성 트리·재현성 붕괴에 더해, MLOps 특유의 **train/serve skew(저장 모델 호환성)** 와 **CUDA/시스템 레벨 결합** 때문에 파이썬 핀만으로는 부족.
- **해결은 계층적**: ① 락파일(uv/pixi/conda-lock) → ② 시스템/CUDA는 pixi·conda → ③ 컨테이너로 봉인(학습=서빙 동일 베이스, digest 핀) → ④ ONNX/SavedModel로 포맷 탈동조화 → ⑤ MLflow 환경 캡처 → ⑥ 단계별 격리(Ray runtime_env/KFP 컴포넌트) → ⑦ Nexus·Renovate·스캔 거버넌스 → ⑧ CI 스모크 테스트.
- **도구**: 순수 PyPI=uv, CUDA/컴파일=pixi(또는 conda+conda-lock). 무엇이든 **컨테이너로 최종 봉인**.

> 한 줄 결론: 파이썬 버전 문제는 "핀을 박았다"로 끝나지 않습니다. **락파일로 파이썬을, pixi/conda로 시스템·CUDA를, 컨테이너로 전체를 봉인하고, MLflow로 학습 환경을 모델에 동봉한 뒤, CI에서 모델 로드·추론을 검증**하는 다층 방어가 MLOps에서의 현실적 해법입니다.
