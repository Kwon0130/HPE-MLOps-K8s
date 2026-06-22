# MLOps 시스템 구축을 위한 사례 기반의 Kubernetes 구성 교육

---

## 강의 개요

이 Repository는 HPE 파트너를 대상으로한 [MLOps 시스템 구축을 위한 사례 기반의 Kubernetes 구성 교육]의 강의 자료를 보관/제공하기 위해 만들어졌습니다.\
교육은 5일에 걸쳐 진행되며 각 과정은 다음과 같습니다.

| 차수                                                  | 교육내용                      | 세부내용                                                                                            |
| ----------------------------------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| [1일차](./day1/training-day1.md)                      | Kubernetes 클러스터 기본 구성 | k8s API용 VIP 구성(kubevip, haproxy+keepalived)                                                     |
|                                                       |                               | NFS CSI Driver를 사용하여 StorageClass 구성                                                         |
|                                                       |                               | 멀티 클러스터 환경을 고려하여MetalLB + Nginx Gateway Fabric를 사용한 Gateway API 기반 네트워킹 구성 |
| [2일차](./day2/training-day2.md)                      | SSO와 Observability           | Keycloak Realm/Client/Role 구성                                                                     |
|                                                       |                               | OIDC 방식 연동 (ArgoCD, Grafana 등)                                                                 |
|                                                       |                               | kube-prometheus-stack으로 모니터링 구성 (Grafana + Prometheus)                                      |
|                                                       |                               | Loki + Fluentbit을 연동하여 로깅 구성                                                               |
| [3일차](./day3/training-day3.md)                      | GitOps 기반 CI/CD             | GitOps에 대한 이해                                                                                  |
|                                                       |                               | Gitlab CI를 활용한 CI 단계 구현 (일부 CD 포함)                                                      |
|                                                       |                               | CI 단계의 Docker Image 빌드 및 버전 관리                                                            |
|                                                       |                               | helm chart repo 생성 및 Gitlab Repository에 적재 방법                                               |
|                                                       |                               | Gitlab CI <-> ArgoCD 연동을 통한 CD 단계 구현                                                       |
|                                                       |                               | ArgoCD를 이용한 멀티 클러스터 배포 구현                                                             |
| [4일차](./day4/training-day4.md)                      | MLOps 구성                    | MLflow, Airflow, Kubeflow, Ray 설치 및 각 기능의 이해                                               |
|                                                       |                               | Host path, PVC, S3 Bucket 연동                                                                      |
|                                                       |                               | MLflow, Airflow, Kubeflow, Ray와 CI/CD 연동                                                         |
|                                                       |                               | KServe 설치 및 Gateway 구성, Scale 정의                                                             |
| [5일차](./day5/training-day5.md)                      | MLOps 파이프라인              | GitLab CI로부터 시작하여 Kubeflow 또는 Ray까지의 자동화된 파이프라인 구현                           |
|                                                       |                               | 파이프라인의 각 결과 확인 (MLflow, S3 Bucket 등)                                                    |
|                                                       |                               | 모델 서빙, 모니터링 동작 확인                                                                       |
| [참조 환경](./reference-architecture/architecture.md) | -                             | 3 Master HA RKE2 Cluster로 구성된 참조 아키텍처                                                     |

---

## 실습환경

> ID/PW: ubuntu / hpetrain

| VM         | IP           | 회사             | 수강생 | VIP           | Wildcard Domain               |
| ---------- | ------------ | ---------------- | ------ | ------------- | ----------------------------- |
| student-01 | 192.168.2.51 | 라온어스         | 윤선빈 | 192.168.2.151 | \*.student-01.mlops.baynex.kr |
| student-02 | 192.168.2.52 | 아이커머         | 서대진 | 192.168.2.152 | \*.student-02.mlops.baynex.kr |
| student-03 | 192.168.2.53 | 아이커머         | 김석환 | 192.168.2.153 | \*.student-03.mlops.baynex.kr |
| student-04 | 192.168.2.54 | 아이커머         | 임수빈 | 192.168.2.154 | \*.student-04.mlops.baynex.kr |
| student-05 | 192.168.2.55 | AST Global       | 신동인 | 192.168.2.155 | \*.student-05.mlops.baynex.kr |
| student-06 | 192.168.2.56 | AST Global       | 주홍범 | 192.168.2.156 | \*.student-06.mlops.baynex.kr |
| student-07 | 192.168.2.57 | 아이리스인포테크 | 한위권 | 192.168.2.157 | \*.student-07.mlops.baynex.kr |
| student-08 | 192.168.2.58 | 에티버스이피에이 | 박정준 | 192.168.2.158 | \*.student-08.mlops.baynex.kr |
| student-09 | 192.168.2.59 | 에티버스이피에이 | 이요한 | 192.168.2.159 | \*.student-09.mlops.baynex.kr |
| student-10 | 192.168.2.60 | 이지컴아이앤씨   | 권재훈 | 192.168.2.160 | \*.student-10.mlops.baynex.kr |
| student-11 | 192.168.2.61 | 이지컴아이앤씨   | 이강민 | 192.168.2.161 | \*.student-11.mlops.baynex.kr |
| student-12 | 192.168.2.62 | SKNS             | 강철원 | 192.168.2.162 | \*.student-12.mlops.baynex.kr |
| student-13 | 192.168.2.63 | 한국정보공학     | 이상진 | 192.168.2.163 | \*.student-13.mlops.baynex.kr |
| student-14 | 192.168.2.64 | ITINFOSOFT       | 황감의 | 192.168.2.164 | \*.student-14.mlops.baynex.kr |

---

## 공용 서비스

| 서비스           | Domain/IP                         | Credentials                                                              |
| ---------------- | --------------------------------- | ------------------------------------------------------------------------ |
| Nexux Repository | registry.baynex.kr                | 불필요                                                                   |
| Harbor           | https://harbor.baynex.kr          | mlops / HPEtrain12345                                                    |
| Rancher          | https://rancher.mlops.baynex.kr   | mlops / HPEtrain12345                                                    |
| ArgoCD           | https://argocd.mlops.baynex.kr    | 구글 SSO                                                                 |
| Gitlab           | https://gitlab.mlops.baynex.kr    | 구글 SSO                                                                 |
| MinIO            | https://minio-api.mlops.baynex.kr | mlflow / bIniepskVvNb3eaGuC67 / UyMznIqSEL0sjhTecWEgkYLYcKHkWDKvFojlRAgi |
| MLflow           | https://mlflow.mlops.baynex.kr    |                                                                          |
| Airflow          | https://airflow.mlops.baynex.kr   | admin / admin                                                            |
| Grafana          | https://grafana.mlops.baynex.kr   | admin / 2d5H2t6f591hmiIsoLQKn5eQv3zAY9ofhltHScPQ                         |
