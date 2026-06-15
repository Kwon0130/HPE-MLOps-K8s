# MLOps 시스템 구축을 위한 사례 기반의 Kubernetes 구성 교육

---

## 강의 개요

이 Repository는 HPE 파트너를 대상으로한 [MLOps 시스템 구축을 위한 사례 기반의 Kubernetes 구성 교육]의 강의 자료를 보관/제공하기 위해 만들어졌습니다.\
교육은 5일에 걸쳐 진행되며 각 과정은 다음과 같습니다.

| 차수  | 교육내용                      | 세부내용                                                                                            |
| ----- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| 1일차 | Kubernetes 클러스터 기본 구성 | k8s API용 VIP 구성(kubevip, haproxy+keepalived)                                                     |
|       |                               | NFS CSI Driver를 사용하여 StorageClass 구성                                                         |
|       |                               | 멀티 클러스터 환경을 고려하여MetalLB + Nginx Gateway Fabric를 사용한 Gateway API 기반 네트워킹 구성 |
| 2일차 | SSO와 Observability           | Keycloak Realm/Client/Role 구성                                                                     |
|       |                               | OIDC 방식 연동 (ArgoCD, Grafana 등)                                                                 |
|       |                               | kube-prometheus-stack으로 모니터링 구성 (Grafana + Prometheus)                                      |
|       |                               | Loki + Fluentbit을 연동하여 로깅 구성                                                               |
| 3일차 | GitOps 기반 CI/CD             | GitOps에 대한 이해                                                                                  |
|       |                               | Gitlab CI를 활용한 CI 단계 구현 (일부 CD 포함)                                                      |
|       |                               | CI 단계의 Docker Image 빌드 및 버전 관리                                                            |
|       |                               | helm chart repo 생성 및 Gitlab Repository에 적재 방법                                               |
|       |                               | Gitlab CI <-> ArgoCD 연동을 통한 CD 단계 구현                                                       |
|       |                               | ArgoCD를 이용한 멀티 클러스터 배포 구현                                                             |
| 4일차 | MLOps 구성                    | MLflow, Airflow, Kubeflow, Ray 설치 및 각 기능의 이해                                               |
|       |                               | Host path, PVC, S3 Bucket 연동                                                                      |
|       |                               | MLflow, Airflow, Kubeflow, Ray와 CI/CD 연동                                                         |
|       |                               | KServe 설치 및 Gateway 구성, Scale 정의                                                             |
| 5일차 | MLOps 파이프라인              | GitLab CI로부터 시작하여 Kubeflow 또는 Ray까지의 자동화된 파이프라인 구현                           |
|       |                               | 파이프라인의 각 결과 확인 (MLflow, S3 Bucket 등)                                                    |
|       |                               | 모델 서빙, 모니터링 동작 확인                                                                       |

---

## 실습환경

> ID/PW: mlops / mlops

| VM           | IP          | 회사             | 수강생 |
| ------------ | ----------- | ---------------- | ------ |
| hpe-mlops-01 | 192.168.1.x | 라온어스         | 윤선빈 |
| hpe-mlops-02 | 192.168.1.x | 아이커머         | 서대진 |
| hpe-mlops-03 | 192.168.1.x | 아이커머         | 김석환 |
| hpe-mlops-04 | 192.168.1.x | 아이커머         | 임수빈 |
| hpe-mlops-05 | 192.168.1.x | AST Global       | 신동인 |
| hpe-mlops-06 | 192.168.1.x | AST Global       | 주홍범 |
| hpe-mlops-07 | 192.168.1.x | 아이리스인포테크 | 한위권 |
| hpe-mlops-08 | 192.168.1.x | ISET-DA          | 전승현 |
| hpe-mlops-09 | 192.168.1.x | ISET-DA          | 유재철 |
| hpe-mlops-10 | 192.168.1.x | 에티버스이피에이 | 박정준 |
| hpe-mlops-11 | 192.168.1.x | 에티버스이피에이 | 이요한 |
| hpe-mlops-12 | 192.168.1.x | 이지컴아이앤씨   | 권재훈 |
| hpe-mlops-13 | 192.168.1.x | 이지컴아이앤씨   | 이강민 |
| hpe-mlops-14 | 192.168.1.x |                  |        |
| hpe-mlops-15 | 192.168.1.x |                  |        |
| hpe-mlops-16 | 192.168.1.x |                  |        |
| hpe-mlops-17 | 192.168.1.x |                  |        |
| hpe-mlops-18 | 192.168.1.x |                  |        |
| hpe-mlops-19 | 192.168.1.x |                  |        |
| hpe-mlops-20 | 192.168.1.x |                  |        |
