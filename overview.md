# RKE2 기반 온프레미스 MLOps 플랫폼 구축 — 5일 교육과정 핸드북

> Kubernetes 클러스터 구성부터 SSO·관측성·GitOps CI/CD·MLOps 구성, 그리고 전체 파이프라인 실습까지를 5일 과정으로 통합한 교육 핸드북입니다. 각 차수는 **학습 목표 → 핵심 개념 정리 → 실습(Lab) → 점검**으로 구성되며, 상세 이론은 부록의 개별 문서를 참조합니다.

---

## 0. 과정 개요

| 항목     | 내용                                                                             |
| -------- | -------------------------------------------------------------------------------- |
| 과정명   | RKE2 기반 온프레미스 MLOps 플랫폼 구축                                           |
| 대상     | 플랫폼/MLOps 엔지니어, K8s 운영자                                                |
| 선수지식 | Linux·컨테이너·Kubernetes 기초, Python 기초                                      |
| 형식     | 5일 집중(이론 + 실습)                                                            |
| 환경     | 온프레미스 RKE2(실습용 단일 또는 common/dev/stg/prd 멀티클러스터), Harbor, MinIO |

### 도구 스택 한눈에

| 영역         | 도구                                              |
| ------------ | ------------------------------------------------- |
| 클러스터/HA  | RKE2, kube-vip                                    |
| 스토리지     | csi-driver-nfs(NFS), MinIO(S3)                    |
| 네트워킹     | MetalLB, NGINX Gateway Fabric(Gateway API)        |
| 인증/SSO     | Keycloak(OIDC/SAML, LDAP federation)              |
| 관측성       | kube-prometheus-stack, Loki + Fluent Bit, Grafana |
| GitOps CI/CD | GitLab, Nexus, Harbor, ArgoCD, Helm               |
| MLOps        | MLflow, Airflow, Kubeflow, Ray(KubeRay), KServe   |

### 5일 흐름

```mermaid
flowchart LR
  d1["1일차<br/>클러스터 기본 구성"] --> d2["2일차<br/>SSO & Observability"]
  d2 --> d3["3일차<br/>GitOps CI/CD"]
  d3 --> d4["4일차<br/>MLOps 구성"]
  d4 --> d5["5일차<br/>MLOps 파이프라인 실습"]
```

### 목표 플랫폼 아키텍처

```mermaid
flowchart TB
  subgraph PLAT["플랫폼(common) 클러스터"]
    gl["GitLab"]; kc["Keycloak"]; argo["ArgoCD"]
    harbor["Harbor"]; nexus["Nexus"]; minio["MinIO"]
    mlflow["MLflow"]
  end
  subgraph RUN["워크로드 클러스터(dev/stg/prd)"]
    kuberay["KubeRay(RayJob/RayService)"]
    serve["서빙(KServe/Ray Serve)"]
    obs["Prometheus/Loki"]
  end
  gl --> argo --> RUN
  kc -. SSO .- gl & argo
  harbor & minio & mlflow -. 사용 .- RUN
```

---

# 1일차 — Kubernetes 클러스터 기본 구성

### 학습 목표

- RKE2와 vanilla k8s의 차이를 이해하고 RKE2로 HA 클러스터를 구성한다.
- kube-vip로 컨트롤 플레인 VIP(HA)를 만든다.
- NFS CSI로 RWX 스토리지를 구성한다.
- MetalLB + NGINX Gateway Fabric로 외부 트래픽 진입을 구성하고, Ingress 대신 Gateway API를 쓰는 이유를 이해한다.

### 핵심 개념 정리

- **RKE2 vs vanilla**: RKE2는 containerd·etcd·CNI·인증서를 번들링한 보안 강화(CIS/FIPS) 배포판. vanilla(kubeadm)는 모든 레이어를 직접 조립(통제력↑, 부담↑). → 부록 A1.
- **kube-vip**: 베어메탈에서 다중 컨트롤플레인의 단일 API 엔드포인트(VIP)를 ARP(L2)/BGP(L3)로 제공. static pod로 부트스트랩, `tls-san`에 VIP 등록이 핵심. → 부록 A2.
- **스토리지**: 분산 학습엔 노드 간 공유가 핵심 → NFS의 **RWX**. NFS(파일·공유) vs SAN(블록·전용)의 차이. → 부록 A3.
- **네트워킹**: MetalLB=외부 IP 할당(L3/L4), NGINX Gateway Fabric=L7 라우팅(Gateway API). **Ingress는 feature-frozen이고 ingress-nginx가 EOL(2026-03)** → Gateway API 권장. → 부록 A4.

### 실습 (Lab)

**Lab 1-1. RKE2 HA 클러스터 + kube-vip**

1. 첫 server에 `/etc/rancher/rke2/config.yaml` 작성(`tls-san`에 VIP 포함) 후 `rke2-server` 기동.
2. `/var/lib/rancher/rke2/agent/pod-manifests/`에 kube-vip static pod 배치(ARP 모드).
3. 추가 server/agent를 `server: https://<VIP>:9345`로 조인.
4. 확인: `kubectl get nodes`, VIP로 `kubectl` 접속.

**Lab 1-2. NFS CSI + RWX PVC**

1. `csi-driver-nfs` 설치(Helm, v4.x).
2. NFS 서버 지정한 `StorageClass(nfs-csi)` 생성.
3. `ReadWriteMany` PVC + 2개 파드에서 동시 마운트 쓰기 테스트.

**Lab 1-3. MetalLB + NGINX Gateway Fabric**

1. MetalLB 설치 + `IPAddressPool`/`L2Advertisement`.
2. Gateway API CRD 설치 → NGF(Helm) 설치.
3. `GatewayClass`/`Gateway`/`HTTPRoute`로 샘플 앱을 외부 IP로 노출, `curl` 확인.

### 점검 체크리스트

- [ ] VIP로 API 접속, 한 server 중단 시 페일오버 확인
- [ ] RWX PVC를 두 노드 파드가 공유
- [ ] Gateway VIP로 HTTP 라우팅 동작

---

# 2일차 — SSO와 Observability

### 학습 목표

- Keycloak의 realm/client/group 개념과 OIDC/SAML 차이를 이해한다.
- Keycloak(LDAP federation) ↔ ArgoCD OIDC 연동 + 프로젝트별 RBAC을 구성한다.
- kube-prometheus-stack으로 메트릭/알림을, Loki+Fluent Bit로 로그를 구성한다.

### 핵심 개념 정리

- **Keycloak**: realm(격리 경계)·client(앱)·group(사용자 묶음)·role·client scope/mapper. **User Federation(LDAP)** vs **Identity Provider(외부 IdP 위임)** 구분. → 부록 B1.
- **OIDC vs SAML**: 신규=OIDC(JSON/JWT, SPA/모바일/API), 레거시=SAML(XML). → 부록 B2.
- **Okta 연동**: 직접 vs Keycloak 브로커링(온프레미스 통제권·로컬 ID·폐쇄망 내성). → 부록 B3.
- **관측성**: 메트릭=Prometheus, 로그=Loki(라벨 인덱싱·저비용) vs ELK(전문검색), 시각화=Grafana. kube-prometheus-stack의 범위(노드/컨테이너/오브젝트/컨트롤플레인)와 ServiceMonitor 확장. → 부록 B4~B7.

### 실습 (Lab)

**Lab 2-1. Keycloak + LDAP federation**

1. Keycloak 설치, realm `corp` 생성.
2. User Federation(LDAP)로 사용자(user-web/was/db) 동기화.
3. 그룹(`argocd-web/was/db`) 생성·배정, OIDC client(`argocd`) + groups 매퍼.

**Lab 2-2. ArgoCD OIDC + 프로젝트별 RBAC**

1. `argocd-cm`에 OIDC(issuer/clientID/groups scope) 설정.
2. `argocd-rbac-cm` `policy.csv`로 그룹→프로젝트 sync 권한(web rw/was ro 등).
3. 사용자별 권한 검증(`argocd admin settings rbac can`). → 부록 B8.

**Lab 2-3. kube-prometheus-stack**

1. Helm 설치(저장소=nfs-csi, `serviceMonitorSelectorNilUsesHelmValues: false`).
2. 샘플 앱에 `ServiceMonitor` 추가 → Prometheus 타깃 UP, Grafana 대시보드 확인.
3. `PrometheusRule`로 알림 1개 작성.

**Lab 2-4. Loki + Fluent Bit**

1. (MinIO 버킷 준비) Loki 설치(SingleBinary), Fluent Bit DaemonSet 설치.
2. Grafana에 Loki 데이터소스 추가 → `{namespace="..."}` LogQL 조회.

### 점검 체크리스트

- [ ] LDAP 사용자로 ArgoCD SSO 로그인, 그룹별 권한 차등 확인
- [ ] ServiceMonitor로 앱 메트릭 수집, 알림 발생
- [ ] Grafana에서 메트릭+로그 동시 조회

---

# 3일차 — GitOps 기반 CI/CD

### 학습 목표

- GitOps 원칙(선언적·버전화·pull·지속조정)과 ArgoCD 운영을 이해한다.
- GitLab CI(빌드/검증) + ArgoCD(배포)로 GitOps 파이프라인을 구성한다.
- Nexus·Harbor·Helm chart repo(Git 소스)를 연동한다.

### 핵심 개념 정리

- **GitOps**: Git이 단일 진실, 에이전트가 pull해 지속 조정. Push(CIOps) 대비 보안·감사·롤백 우수. → 부록 C1.
- **분리 원칙**: CI는 "이미지+원하는 상태(매니페스트) 갱신"까지, CD(ArgoCD)는 "Git을 pull해 배포". → 부록 C2.
- **설계 조합**: 의존성=Nexus proxy, 이미지=Harbor, 차트=GitLab Helm chart repo, 배포=ArgoCD. 자동배포 시 GitOps 순수성(버전 고정) 주의. → 부록 C3.
- **Helm chart repo(Git 소스)**: 차트 소스를 Git에 두고 ArgoCD가 렌더. 운영은 `targetRevision` 고정. → 부록 C4.
- **멀티클러스터 + 유저 RBAC 배포**: 클러스터 타깃=Application destination, 권한=Keycloak 그룹→ArgoCD RBAC. → 부록 C5.

### 실습 (Lab)

**Lab 3-1. ArgoCD + Git chart repo(Git 소스)**

1. GitLab에 manifest repo 생성, `charts/<app>` 표준 Helm 구조 + 환경별 values.
2. ArgoCD에 repo 등록 + `Application`(repoURL/path/valueFiles), 동기화.

**Lab 3-2. GitLab CI 파이프라인**

1. `.gitlab-ci.yml`: build(docker/Kaniko)→Harbor push→manifest 태그 갱신(yq).
2. Nexus proxy를 빌드 의존성 소스로 설정.

**Lab 3-3. ArgoCD sync 연동(엔드투엔드)**

1. CI 마지막 잡에서 `argocd app sync`(또는 auto-sync) 트리거.
2. 코드 push → 이미지 빌드 → 태그 갱신 → 자동 배포 전체 흐름 확인.

**Lab 3-4. (심화) 멀티클러스터 + 그룹 기반 배포 게이트**

1. ArgoCD에 dev/stg/prd 클러스터 등록, AppProject destination 제한.
2. Keycloak 그룹이 GitLab 잡 게이트 + ArgoCD sync 권한을 동시 통제. → 부록 C5.

### 점검 체크리스트

- [ ] push → 자동 빌드·배포 동작
- [ ] 차트 변경이 Git→ArgoCD로 반영, 수동 변경은 self-heal로 복구
- [ ] (심화) 사용자 그룹에 따라 배포 가능한 클러스터가 제한됨

---

# 4일차 — MLOps 구성

### 학습 목표

- MLflow·Airflow·Kubeflow·Ray의 역할(계층)과 통합 방식을 이해한다.
- MLflow+MinIO, KubeRay, (개요)Kubeflow/Airflow를 구성한다.
- 모델 서빙(KServe/Ray Serve)과 파이썬 의존성 문제 해법을 이해한다.

### 핵심 개념 정리

- **4 도구의 계층**: Airflow=스케줄, Kubeflow=K8s ML 파이프라인, Ray=분산 실행, MLflow=추적/레지스트리. 경쟁이 아니라 보완. → 부록 D1.
- **GitOps와 통합**: GitOps가 플랫폼·파이프라인 정의·서빙을 배포하고, MLflow 모델 승격이 Git write-back→ArgoCD로 "모델 CD"를 이룸. → 부록 D2.
- **모델 서빙**: scale-to-zero가 필요하면 KServe(Knative 네이티브). 콜드스타트 트레이드오프 이해. → 부록 D3.
- **파이썬 의존성**: 락파일(uv/순수PyPI, pixi·conda/CUDA)→컨테이너 봉인→MLflow 환경캡처→CI 검증. train/serve skew·CUDA 결합 주의. → 부록 D4.
- **학습 데이터 평면**: 대용량/아티팩트=S3(MinIO), 워커 공유=RWX PVC, 임시=hostPath/emptyDir. → 부록 D5.

### 실습 (Lab)

**Lab 4-1. MLflow + MinIO**

1. MinIO 설치 + 버킷(`mlflow`) 생성, 자격증명 Secret.
2. MLflow 설치(메타DB=PostgreSQL, 아티팩트=MinIO), UI 접속.
3. 로컬에서 `mlflow.log_*`로 실험 1건 기록·확인.

**Lab 4-2. KubeRay + RayJob**

1. KubeRay operator 설치.
2. 간단 RayJob(분산 합성 데이터 학습) 실행, MLflow 로깅 확인.

**Lab 4-3. (개요) Kubeflow / Airflow**

1. Kubeflow Pipelines 또는 Airflow(git-sync DAG) 설치 개요·데모.
2. 오케스트레이션→Ray 트리거 패턴 시연.

**Lab 4-4. 서빙 + 의존성 관리**

1. KServe(또는 Ray Serve) 설치, MLflow 모델로 서빙 맛보기.
2. uv/pixi로 학습 의존성 락 → 이미지 빌드 → 동일 환경 재현 실습.

### 점검 체크리스트

- [ ] RayJob 결과가 MLflow(메트릭)+MinIO(체크포인트)에 적재
- [ ] 모델이 MLflow Registry에 등록
- [ ] 서빙 엔드포인트로 예측 응답 수신

---

# 5일차 — MLOps 파이프라인 실습 (캡스톤)

### 학습 목표

지금까지 구성한 모든 요소를 결합해, **코드 push 한 번으로 분산 학습부터 추론 서빙까지** 이어지는 전체 MLOps 파이프라인을 직접 구축·동작시킨다.

### 실습 시나리오 (전체 흐름)

```mermaid
flowchart LR
  push["① push(Python+Ray 코드)"] --> ci["② CI: Ray 이미지 빌드 → Harbor"]
  ci --> bump["③ chart repo 이미지 태그 갱신"]
  bump --> sync["④ argocd app sync (auto-sync off)"]
  sync --> rayjob["⑤ RayJob 분산 학습"]
  rayjob --> store["⑥ MLflow(메트릭/모델) + MinIO(체크포인트)"]
  store --> promote["⑦ 모델 승격 → ray-serve values 갱신"]
  promote --> serve["⑧ RayService 추론 서빙(상시)"]
```

### 실습 (Lab) — 부록 E의 예제 코드 사용

**Lab 5-1. 저장소 준비**

1. 앱 소스 repo(프로젝트 A): `train.py`, `serve.py`, `Dockerfile`(Ray base), `.gitlab-ci.yml`.
2. Helm chart repo(프로젝트 B): `charts/ray-train`(RayJob), `charts/ray-serve`(RayService).
3. ArgoCD App 등록: `ray-train`, `ray-serve`(둘 다 auto-sync off).

**Lab 5-2. 학습 파이프라인 실행**

1. 앱 repo에 push → CI(빌드→Harbor→태그 갱신→`argocd app sync ray-train`).
2. RayJob 분산 학습 실행 → MLflow에 `ray-demo-model` 등록, MinIO에 체크포인트.

**Lab 5-3. 모델 CD → 추론 서빙**

1. 검증된 모델 버전으로 `charts/ray-serve/values.yaml`의 `model.uri` 갱신(커밋).
2. `argocd app sync ray-serve` → RayService가 모델 로드·무중단 배포.
3. 서빙 테스트: `port-forward` 후 `curl`로 예측 요청.

**Lab 5-4. (심화) 자동화·운영화**

1. 학습 CI 뒤에 "모델 승격→values 갱신→sync ray-serve" 잡 추가(운영은 MR 승인 게이트).
2. 관측성(2일차)·RBAC(2/3일차)과 결합해 종합 점검.

### 점검 체크리스트

- [ ] push 한 번으로 빌드→배포→학습→적재가 자동 진행
- [ ] MLflow/MinIO에 학습 산출물 적재
- [ ] 모델 승격 후 RayService가 새 모델로 무중단 갱신
- [ ] 서빙 엔드포인트 예측 응답 정상

---

## 부록 A — 상세 문서 인덱스 (지금까지의 정리 자료)

> 각 차수의 깊은 이론·설정은 아래 개별 문서를 참조하세요(이미 제공된 파일).

**1일차**

- A1 `vanilla-k8s-vs-rke2.md` — RKE2 vs vanilla 설치·구성 비교
- A2 `rke2-kube-vip.md` — kube-vip VIP LB(HA)
- A3 `k8s-csi-nfs-vs-san.md` — CSI/NFS, NFS vs SAN, csi-driver-nfs 설치
- A4 `metallb-nginx-gateway-fabric.md` — MetalLB + NGF, Ingress 비권장

**2일차**

- B1 `keycloak-concepts-oidc-sso.md` — Keycloak 개념·OIDC·SSO
- B2 `keycloak-oidc-vs-saml.md` — OIDC vs SAML
- B3 `okta-direct-vs-keycloak-broker.md` — Okta 직접 vs 브로커링
- B4 `k8s-monitoring-observability.md` — 관측성 솔루션 분석
- B5 `kube-prometheus-stack-guide.md` — 메트릭 구성
- B6 `elk-vs-loki-fluentbit.md` — 로깅 비교
- B7 `loki-fluentbit-guide.md` — Loki+Fluent Bit 구성
- B8 `keycloak-argocd-oidc-rbac.md` — Keycloak↔ArgoCD OIDC+RBAC

**3일차**

- C1 `gitops-concept-operations.md` — GitOps 개념·운영
- C2 `gitlab-gitops-cicd.md` — GitLab CI/CD + GitOps(CI/CD 분리)
- C3 `gitlab-nexus-harbor-argocd-design.md` — Nexus/Harbor/ArgoCD 설계
- C4 `gitlab-helm-chart-repo-git-source.md` — Helm chart repo(Git 소스)
- C5 `multicluster-gitlab-argocd-rbac-deploy.md` — 멀티클러스터 + 유저 RBAC 배포

**4일차**

- D1 `mlops-tools-mlflow-airflow-kubeflow-ray.md` — 4개 도구 개론
- D2 `gitops-mlops-integration-cicd.md` — GitOps에 MLOps 연동
- D3 `model-serving-kserve-comparison.md` — 서빙 비교·KServe(scale-to-zero)
- D4 `mlops-python-dependency-problem.md` — 파이썬 의존성 문제·해법
- D5 `training-pod-storage-hostpath-pvc-s3.md` — 학습 파드 스토리지

**5일차**

- E `ray-pipeline-example/` — 전체 파이프라인 예제 코드(앱 repo + chart repo + argocd)
  - `app/{train.py, serve.py, Dockerfile, requirements.txt, .gitlab-ci.yml}`
  - `chart-repo/charts/{ray-train, ray-serve}`
  - `argocd/{application.yaml, application-serve.yaml}`
  - `README.md`
- E보조 `ray-pipeline-gitlab-ci-guide.md`, `gitlab-nexus-harbor-argocd-design.md`

---

## 부록 B — 사전 준비(공통 인프라)

실습 전 또는 1일차에 다음을 준비합니다.

- RKE2 클러스터(실습용 최소 3노드 권장: HA·분산 학습 체험)
- Harbor(이미지), Nexus(proxy), MinIO(S3), PostgreSQL(MLflow 메타DB)
- GitLab(소스/CI/chart repo), 시크릿(`harbor-cred`, `s3-creds`, GitLab/ArgoCD 토큰)

## 부록 C — 용어집(발췌)

RKE2, kube-vip(VIP), CNI, RWX/RWO, MetalLB, Gateway API, Keycloak(realm/client/group), OIDC/SAML, GitOps, ArgoCD(Application/AppProject), Helm chart repo, MLflow(Tracking/Registry), KubeRay(RayJob/RayService), KServe(scale-to-zero), train/serve skew.

---

> **운영 팁(전 과정 공통)**: ① 모든 배포는 Git→ArgoCD(선언적·감사·롤백), ② 인증은 Keycloak SSO로 일원화, ③ 의존성은 락+컨테이너 봉인, ④ 운영(prd)은 버전 고정 + 승인 게이트, ⑤ 학습 데이터/아티팩트는 MinIO·RWX PVC로 분리.
