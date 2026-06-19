# MLOps Pipeline for CIFAR Model Training

---

## CI/CD Variables

![[Pasted image 20260619105046.png]]
- GitLab -> Settings -> CI/CD -> Variables -> Add variable
- 아래 값들 등록

|       Key        |          Value           | Masked 여부 |                     비고                     |
|:----------------:|:------------------------:|:-----------:|:--------------------------------------------:|
| AIRFLOW_USERNAME |          admin           |      N      |                                              |
| AIRFLOW_PASSWORD |          admin           |      N      | Masked 해야하나 정책 관련 임시 Non Mask 실행 |
| ARGOCD_USERNAME  |          admin           |      N      |                                              |
| ARGOCD_PASSWORD  | 아래 명령어 실행 후 기입 |      Y      |                                              |
|   HARBOR_USER    |          admin           |      N      |                                              |
| HARBOR_PASSWORD  |      HPEtrain12345       |      Y      |                                              |

argocd password 확인
```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

## .gitlab-ci.yml

```yaml
stages:
  - build-image
  - deploy

workflow:
  rules:
    - if: '$CI_COMMIT_TAG =~ /^gitlab-v\d+\.\d+\.\d+$/'
    - if: '$CI_COMMIT_TAG =~ /^airflow-v\d+\.\d+\.\d+$/'
    - when: never

variables:
  HARBOR_REGISTRY: harbor.baynex.kr
  HARBOR_PROJECT: mlops
  IMAGE_NAME: ray-cifar10
  IMAGE_REPOSITORY: harbor.baynex.kr/mlops/ray-cifar10
  DEPLOY_REPO_URL: https://gitlab.mlops.baynex.kr/hjkim/deploy-repo.git
  ARGOCD_SERVER: argocd.mlops.baynex.kr
  ARGOCD_CLI_VERSION: v3.4.3
  ARGOCD_BASE_APP_NAME: ray-cifar10
  RAY_NAMESPACE: ray-demo
  AIRFLOW_URL: https://airflow.mlops.baynex.kr
  AIRFLOW_DAG_ID: argocd_ray_sync

build-image:
  stage: build-image
  image: docker:24.0.5
  services:
    - docker:24.0.5-dind
  variables:
    DOCKER_TLS_CERTDIR: /certs
  before_script:
    - echo "$HARBOR_PASSWORD" | docker login "$HARBOR_REGISTRY" -u "$HARBOR_USER" --password-stdin
  script:
    - docker build --pull -t "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" .
    - docker tag "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA" "$IMAGE_REPOSITORY:latest"
    - docker push "$IMAGE_REPOSITORY:$CI_COMMIT_SHORT_SHA"
    - docker push "$IMAGE_REPOSITORY:latest"
  rules:
    - if: '$CI_COMMIT_TAG =~ /^gitlab-v\d+\.\d+\.\d+$/'
    - if: '$CI_COMMIT_TAG =~ /^airflow-v\d+\.\d+\.\d+$/'

sync-with-argocd:
  stage: deploy
  image: alpine:3.20
  needs:
    - build-image
  before_script:
    - apk add --no-cache curl ca-certificates
    - curl -sSL -o /usr/local/bin/argocd "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_CLI_VERSION}/argocd-linux-amd64"
    - chmod +x /usr/local/bin/argocd
  script:
    - |
      set -eu
      SAFE_TAG="$(printf '%s' "$CI_COMMIT_TAG" | tr '.' '-')"
      APP_NAME="${ARGOCD_BASE_APP_NAME}-${SAFE_TAG}"
      ARGOCD="argocd --grpc-web --insecure"
      $ARGOCD login "$ARGOCD_SERVER" \
        --username "$ARGOCD_USERNAME" \
        --password "$ARGOCD_PASSWORD"
      $ARGOCD app create "$APP_NAME" \
        --upsert \
        --project default \
        --repo "$DEPLOY_REPO_URL" \
        --revision main \
        --path charts/ray \
        --dest-server https://kubernetes.default.svc \
        --dest-namespace "$RAY_NAMESPACE" \
        --sync-option CreateNamespace=true \
        --helm-set appName="$APP_NAME" \
        --helm-set image.repository="$IMAGE_REPOSITORY" \
        --helm-set image.tag="$CI_COMMIT_SHORT_SHA"
      $ARGOCD app sync "$APP_NAME"
      $ARGOCD app wait "$APP_NAME" --sync --operation --timeout 600
  rules:
    - if: '$CI_COMMIT_TAG =~ /^gitlab-v\d+\.\d+\.\d+$/'

trigger-airflow:
  stage: deploy
  image: python:3.11-alpine
  needs:
    - build-image
  script:
    - |
      python - <<'PY'
      import json
      import os
      import urllib.error
      import urllib.request

      airflow_url = os.environ["AIRFLOW_URL"].rstrip("/")
      dag_id = os.environ["AIRFLOW_DAG_ID"]
      image_repository = os.environ["IMAGE_REPOSITORY"]
      tag = os.environ["CI_COMMIT_TAG"]
      safe_tag = tag.replace(".", "-")
      app_name = f"{os.environ['ARGOCD_BASE_APP_NAME']}-{safe_tag}"

      def call(method, url, payload=None, token=None):
          data = None if payload is None else json.dumps(payload).encode("utf-8")
          headers = {"Content-Type": "application/json"}
          if token:
              headers["Authorization"] = f"Bearer {token}"
          request = urllib.request.Request(url, data=data, headers=headers, method=method)
          try:
              with urllib.request.urlopen(request, timeout=60) as response:
                  body = response.read().decode("utf-8")
                  return json.loads(body) if body else {}
          except urllib.error.HTTPError as exc:
              print(exc.read().decode("utf-8"))
              raise

      token_response = call(
          "POST",
          f"{airflow_url}/auth/token",
          {
              "username": os.environ["AIRFLOW_USERNAME"],
              "password": os.environ["AIRFLOW_PASSWORD"],
          },
      )
      token = token_response["access_token"]
      payload = {
          "dag_run_id": f"{tag}-{os.environ['CI_PIPELINE_ID']}",
          "logical_date": None,
          "conf": {
              "app_name": app_name,
              "repo_url": os.environ["DEPLOY_REPO_URL"],
              "target_revision": "main",
              "dest_namespace": os.environ["RAY_NAMESPACE"],
              "image_repository": image_repository,
              "image_tag": os.environ["CI_COMMIT_SHORT_SHA"],
          },
      }
      result = call(
          "POST",
          f"{airflow_url}/api/v2/dags/{dag_id}/dagRuns",
          payload,
          token,
      )
      print(json.dumps(result, indent=2, sort_keys=True))
      PY
  rules:
    - if: '$CI_COMMIT_TAG =~ /^airflow-v\d+\.\d+\.\d+$/'
```

## CIFAR python code
```python
from __future__ import annotations

import json
import os
import pickle
import time
from pathlib import Path
from typing import Any

import boto3
import mlflow
import mlflow.sklearn
import numpy as np
import ray
from sklearn.linear_model import SGDClassifier
from sklearn.metrics import accuracy_score, log_loss


LABEL_NAMES = [
    "airplane",
    "automobile",
    "bird",
    "cat",
    "deer",
    "dog",
    "frog",
    "horse",
    "ship",
    "truck",
]


def env_int(name: str, default: int) -> int:
    raw = os.getenv(name)
    if raw is None or raw == "":
        return default
    return int(raw)


def load_batch(path: Path) -> tuple[np.ndarray, np.ndarray]:
    with path.open("rb") as fp:
        batch = pickle.load(fp, encoding="latin1")
    data = np.asarray(batch["data"], dtype=np.uint8)
    labels = np.asarray(batch["labels"], dtype=np.int64)
    return data, labels


def load_cifar10(
    root: Path,
    max_train_samples: int,
    max_test_samples: int,
) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]:
    data_dir = root / "cifar-10-batches-py"
    if not data_dir.exists():
        raise FileNotFoundError(
            f"CIFAR10 directory not found: {data_dir}. "
            "Run the cifar10-download Kubernetes Job first."
        )

    train_parts = []
    loaded_train = 0
    for idx in range(1, 6):
        data, labels = load_batch(data_dir / f"data_batch_{idx}")
        train_parts.append((data, labels))
        loaded_train += len(data)
        if 0 < max_train_samples <= loaded_train:
            break

    train_x = np.concatenate([part[0] for part in train_parts], axis=0)
    train_y = np.concatenate([part[1] for part in train_parts], axis=0)
    test_x, test_y = load_batch(data_dir / "test_batch")
    train_x, train_y, test_x, test_y = sample_dataset(
        train_x,
        train_y,
        test_x,
        test_y,
        max_train_samples,
        max_test_samples,
    )
    return (
        train_x.astype(np.float32) / 255.0,
        train_y,
        test_x.astype(np.float32) / 255.0,
        test_y,
    )


def sample_dataset(
    train_x: np.ndarray,
    train_y: np.ndarray,
    test_x: np.ndarray,
    test_y: np.ndarray,
    max_train_samples: int,
    max_test_samples: int,
) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]:
    rng = np.random.default_rng(42)
    if 0 < max_train_samples < len(train_x):
        idx = rng.choice(len(train_x), size=max_train_samples, replace=False)
        train_x = train_x[idx]
        train_y = train_y[idx]
    if 0 < max_test_samples < len(test_x):
        idx = rng.choice(len(test_x), size=max_test_samples, replace=False)
        test_x = test_x[idx]
        test_y = test_y[idx]
    return train_x, train_y, test_x, test_y


def upload_summary(summary: dict[str, Any]) -> str | None:
    bucket = os.getenv("S3_BUCKET")
    endpoint_url = os.getenv("S3_ENDPOINT_URL")
    if not bucket or not endpoint_url:
        return None

    key = f"cifar10/runs/{summary['run_id']}/summary.json"
    client = boto3.client("s3", endpoint_url=endpoint_url)
    client.put_object(
        Bucket=bucket,
        Key=key,
        Body=json.dumps(summary, indent=2).encode("utf-8"),
        ContentType="application/json",
    )
    return f"s3://{bucket}/{key}"


@ray.remote(num_cpus=1)
def train_remote(
    cifar10_root: str,
    max_train_samples: int,
    max_test_samples: int,
    run_name_prefix: str,
    image_tag: str,
) -> dict[str, Any]:
    started_at = time.time()
    train_x, train_y, test_x, test_y = load_cifar10(
        Path(cifar10_root),
        max_train_samples,
        max_test_samples,
    )

    mlflow.set_tracking_uri(os.getenv("MLFLOW_TRACKING_URI", "http://mlflow.mlflow.svc.cluster.local"))
    mlflow.set_experiment(os.getenv("MLFLOW_EXPERIMENT_NAME", "ray-cifar10-demo"))

    model = SGDClassifier(
        loss="log_loss",
        max_iter=20,
        tol=1e-3,
        random_state=42,
        n_jobs=1,
    )

    run_name = f"{run_name_prefix}-{image_tag}"
    with mlflow.start_run(run_name=run_name) as run:
        model.fit(train_x, train_y)
        pred = model.predict(test_x)
        probabilities = model.predict_proba(test_x)
        accuracy = float(accuracy_score(test_y, pred))
        loss = float(log_loss(test_y, probabilities, labels=list(range(10))))
        elapsed_seconds = round(time.time() - started_at, 3)

        mlflow.log_params(
            {
                "image_tag": image_tag,
                "train_samples": int(len(train_x)),
                "test_samples": int(len(test_x)),
                "model": "SGDClassifier",
                "classes": ",".join(LABEL_NAMES),
            }
        )
        mlflow.log_metrics(
            {
                "accuracy": accuracy,
                "log_loss": loss,
                "elapsed_seconds": elapsed_seconds,
            }
        )
        mlflow.sklearn.log_model(model, artifact_path="model")

        summary = {
            "run_id": run.info.run_id,
            "run_name": run_name,
            "image_tag": image_tag,
            "accuracy": accuracy,
            "log_loss": loss,
            "elapsed_seconds": elapsed_seconds,
            "train_samples": int(len(train_x)),
            "test_samples": int(len(test_x)),
        }
        summary["s3_summary_uri"] = upload_summary(summary)
        mlflow.log_dict(summary, "summary.json")
        return summary


def main() -> None:
    cifar10_root = os.getenv("CIFAR10_ROOT", "/mnt/datasets/cifar10")
    max_train_samples = env_int("MAX_TRAIN_SAMPLES", 1000)
    max_test_samples = env_int("MAX_TEST_SAMPLES", 200)
    run_name_prefix = os.getenv("RUN_NAME_PREFIX", "ray-cifar10")
    image_tag = os.getenv("IMAGE_TAG", "local")

    try:
        ray.init(address="auto", ignore_reinit_error=True)
    except Exception:
        ray.init(ignore_reinit_error=True)

    result = ray.get(
        train_remote.remote(
            cifar10_root,
            max_train_samples,
            max_test_samples,
            run_name_prefix,
            image_tag,
        )
    )
    print(json.dumps(result, indent=2, sort_keys=True))


if __name__ == "__main__":
    main()
```

## dockerfile
```dockerfile
FROM rayproject/ray:2.40.0-py311

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src ./src
ENV PYTHONPATH=/app \

CMD ["python", "-m", "src.train_cifar10"]
```

## RayJob Helm Chart
```yaml
appName: ray-cifar10

image:
  repository: harbor.baynex.kr/mlops/ray-cifar10
  tag: latest
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: harbor-cred

job:
  entrypoint: "python -m src.train_cifar10"
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 900
  backoffLimit: 0

ray:
  version: "2.40.0"

head:
  cpu: "1"
  memory: "2Gi"

worker:
  replicas: 1
  cpu: "1"
  memory: "2Gi"

dataset:
  pvcName: cifar10-dataset
  mountPath: /mnt/datasets/cifar10

mlflow:
  trackingUri: http://mlflow.mlflow.svc.cluster.local
  experimentName: ray-cifar10-demo

s3:
  endpointUrl: http://minio.minio.svc.cluster.local:9000
  bucket: ray
  region: us-east-1
  secretName: ray-minio-credentials

env:
  cifar10Download: "false"
  maxTrainSamples: "1000"
  maxTestSamples: "200"
  runNamePrefix: ray-cifar10
  awsEc2MetadataDisabled: "true"

commonLabels:
  app.kubernetes.io/part-of: mlops-training
  app.kubernetes.io/component: ray-cifar10

dashboard:
  enabled: false
  host: ray-cifar10.mlops.baynex.kr
  serviceName: ""
```

### helm chart directory structure
```
.
└── ray
    ├── Chart.yaml
    ├── templates
    │   ├── _helpers.tpl
    │   ├── httproute.yaml
    │   └── rayjob.yaml
    └── values.yaml
```

### Chart.yaml
```yaml
apiVersion: v2
name: ray-cifar10
version: 0.1.0
description: Simple RayJob chart for CIFAR10 MLOps training demo
type: application
appVersion: "0.1.0"
```

### values.yaml
```yaml
appName: ray-cifar10

image:
  repository: harbor.baynex.kr/mlops/ray-cifar10
  tag: latest
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: harbor-cred

job:
  entrypoint: "python -m src.train_cifar10"
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 900
  backoffLimit: 0

ray:
  version: "2.40.0"

head:
  cpu: "1"
  memory: "2Gi"

worker:
  replicas: 1
  cpu: "1"
  memory: "2Gi"

dataset:
  pvcName: cifar10-dataset
  mountPath: /mnt/datasets/cifar10

mlflow:
  trackingUri: http://mlflow.mlflow.svc.cluster.local
  experimentName: ray-cifar10-demo

s3:
  endpointUrl: http://minio.minio.svc.cluster.local:9000
  bucket: ray
  region: us-east-1
  secretName: ray-minio-credentials

env:
  cifar10Download: "false"
  maxTrainSamples: "1000"
  maxTestSamples: "200"
  runNamePrefix: ray-cifar10
  awsEc2MetadataDisabled: "true"

commonLabels:
  app.kubernetes.io/part-of: mlops-training
  app.kubernetes.io/component: ray-cifar10

dashboard:
  enabled: false
  host: ray-cifar10.mlops.baynex.kr
  serviceName: ""
```

### templates/rayjob.yaml

```yaml
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: {{ include "ray-cifar10.name" . }}
  labels:
{{ include "ray-cifar10.labels" . | indent 4 }}
spec:
  entrypoint: {{ .Values.job.entrypoint | quote }}
  shutdownAfterJobFinishes: {{ .Values.job.shutdownAfterJobFinishes }}
  ttlSecondsAfterFinished: {{ .Values.job.ttlSecondsAfterFinished }}
  backoffLimit: {{ .Values.job.backoffLimit }}
  runtimeEnvYAML: |
    env_vars:
      CIFAR10_ROOT: {{ .Values.dataset.mountPath | quote }}
      CIFAR10_DOWNLOAD: {{ .Values.env.cifar10Download | quote }}
      MAX_TRAIN_SAMPLES: {{ .Values.env.maxTrainSamples | quote }}
      MAX_TEST_SAMPLES: {{ .Values.env.maxTestSamples | quote }}
      MLFLOW_TRACKING_URI: {{ .Values.mlflow.trackingUri | quote }}
      MLFLOW_EXPERIMENT_NAME: {{ .Values.mlflow.experimentName | quote }}
      RUN_NAME_PREFIX: {{ .Values.env.runNamePrefix | quote }}
      IMAGE_TAG: {{ .Values.image.tag | quote }}
      S3_ENDPOINT_URL: {{ .Values.s3.endpointUrl | quote }}
      MLFLOW_S3_ENDPOINT_URL: {{ .Values.s3.endpointUrl | quote }}
      S3_BUCKET: {{ .Values.s3.bucket | quote }}
      AWS_DEFAULT_REGION: {{ .Values.s3.region | quote }}
      AWS_EC2_METADATA_DISABLED: {{ .Values.env.awsEc2MetadataDisabled | quote }}
  submitterPodTemplate:
    spec:
      restartPolicy: Never
      imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 8 }}
      containers:
        - name: ray-job-submitter
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          envFrom:
            - secretRef:
                name: {{ .Values.s3.secretName }}
  rayClusterSpec:
    rayVersion: {{ .Values.ray.version | quote }}
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
      template:
        metadata:
          labels:
{{ include "ray-cifar10.labels" . | indent 12 }}
        spec:
          imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 12 }}
          volumes:
            - name: cifar10-data
              persistentVolumeClaim:
                claimName: {{ .Values.dataset.pvcName }}
          containers:
            - name: ray-head
              image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
              imagePullPolicy: {{ .Values.image.pullPolicy }}
              ports:
                - containerPort: 6379
                  name: gcs-server
                - containerPort: 8265
                  name: dashboard
                - containerPort: 10001
                  name: client
              envFrom:
                - secretRef:
                    name: {{ .Values.s3.secretName }}
              volumeMounts:
                - name: cifar10-data
                  mountPath: {{ .Values.dataset.mountPath }}
              resources:
                requests:
                  cpu: {{ .Values.head.cpu | quote }}
                  memory: {{ .Values.head.memory | quote }}
                limits:
                  cpu: {{ .Values.head.cpu | quote }}
                  memory: {{ .Values.head.memory | quote }}
    workerGroupSpecs:
      - groupName: cpu-workers
        replicas: {{ .Values.worker.replicas }}
        minReplicas: 0
        maxReplicas: {{ .Values.worker.replicas }}
        rayStartParams: {}
        template:
          metadata:
            labels:
{{ include "ray-cifar10.labels" . | indent 14 }}
          spec:
            imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 14 }}
            volumes:
              - name: cifar10-data
                persistentVolumeClaim:
                  claimName: {{ .Values.dataset.pvcName }}
            containers:
              - name: ray-worker
                image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
                imagePullPolicy: {{ .Values.image.pullPolicy }}
                envFrom:
                  - secretRef:
                      name: {{ .Values.s3.secretName }}
                volumeMounts:
                  - name: cifar10-data
                    mountPath: {{ .Values.dataset.mountPath }}
                resources:
                  requests:
                    cpu: {{ .Values.worker.cpu | quote }}
                    memory: {{ .Values.worker.memory | quote }}
                  limits:
                    cpu: {{ .Values.worker.cpu | quote }}
                    memory: {{ .Values.worker.memory | quote }}
```


### templates/httproute.yaml
```yaml
{{- if .Values.dashboard.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: {{ include "ray-cifar10.name" . }}-dashboard
  labels:
{{ include "ray-cifar10.labels" . | indent 4 }}
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
      sectionName: https
  hostnames:
    - {{ .Values.dashboard.host | quote }}
  rules:
    - backendRefs:
        - name: {{ required "dashboard.serviceName must be set when dashboard.enabled=true" .Values.dashboard.serviceName }}
          port: 8265
      matches:
        - path:
            type: PathPrefix
            value: /
{{- end }}
```
## Airflow DAG
```python
from __future__ import annotations

import pendulum
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator
from airflow.providers.cncf.kubernetes.secret import Secret
from airflow.sdk import DAG

ARGOCD_SERVER = "argocd-server.argocd.svc.cluster.local:80"
DEFAULT_REPO_URL = "https://gitlab.mlops.baynex.kr/hjkim/deploy-repo.git"
DEFAULT_NAMESPACE = "ray-demo"
DEFAULT_IMAGE_REPOSITORY = "harbor.baynex.kr/mlops/ray-cifar10"

argocd_username = Secret(
    deploy_type="env",
    deploy_target="ARGOCD_USERNAME",
    secret="argocd-credentials",
    key="username",
)
argocd_password = Secret(
    deploy_type="env",
    deploy_target="ARGOCD_PASSWORD",
    secret="argocd-credentials",
    key="password",
)

with DAG(
    dag_id="argocd_ray_sync",
    start_date=pendulum.datetime(2026, 1, 1, tz="UTC"),
    schedule=None,
    catchup=False,
    tags=["mlops-training", "ray", "argocd"],
) as dag:
    KubernetesPodOperator(
        task_id="upsert_and_sync_ray_application",
        name="argocd-ray-sync",
        namespace="airflow",
        image="quay.io/argoproj/argocd:v3.4.3",
        image_pull_policy="IfNotPresent",
        cmds=["sh", "-ec"],
        arguments=[
            r"""
APP_NAME='{{ dag_run.conf.get("app_name", "ray-cifar10-airflow") }}'
REPO_URL='{{ dag_run.conf.get("repo_url", "https://gitlab.mlops.baynex.kr/hjkim/deploy-repo.git") }}'
TARGET_REVISION='{{ dag_run.conf.get("target_revision", "main") }}'
DEST_NAMESPACE='{{ dag_run.conf.get("dest_namespace", "ray-demo") }}'
IMAGE_REPOSITORY='{{ dag_run.conf.get("image_repository", "harbor.baynex.kr/mlops/ray-cifar10") }}'
IMAGE_TAG='{{ dag_run.conf.get("image_tag", "latest") }}'

argocd login "${ARGOCD_SERVER}" \
  --username "${ARGOCD_USERNAME}" \
  --password "${ARGOCD_PASSWORD}" \
  --plaintext

argocd app create "${APP_NAME}" \
  --upsert \
  --project default \
  --repo "${REPO_URL}" \
  --revision "${TARGET_REVISION}" \
  --path charts/ray \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace "${DEST_NAMESPACE}" \
  --sync-option CreateNamespace=true \
  --helm-set appName="${APP_NAME}" \
  --helm-set image.repository="${IMAGE_REPOSITORY}" \
  --helm-set image.tag="${IMAGE_TAG}"

argocd app sync "${APP_NAME}"
argocd app wait "${APP_NAME}" --sync --operation --timeout 600
            """
        ],
        env_vars={"ARGOCD_SERVER": ARGOCD_SERVER},
        secrets=[argocd_username, argocd_password],
        get_logs=True,
        is_delete_operator_pod=True,
        in_cluster=True,
    )
```