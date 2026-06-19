# 5일차 교육

> 제시된 흐름으로 직접 MLOps Pipeline 구현해보기

---

## MLOps Pipeline 전체 흐름

![MLOps Pipeline](./image/day5-mlops-pipeline.png)

---

## 실슴 Pipeline

![hands-on-pipeline](./image/day5-only-pipeline.png)

---

## 1. Gitlab project 생성

1. 소스코드 프로젝트, helm chart 프로젝트 생성
2. python 학습용 샘플 코드 준비
3. RayJob helm chart 생성

---

## 2. .gitlab-ci.yml 생성

1. 소스코드 commit/push시 트리거하도록 정의
2. 이미지 빌드, helm chart업데이트, argocd app 생성/sync의 순서로 stage/job 정의
3. 베이스 이미지는 rayproject/ray:2.9.0로 진행
4. 이미지 빌드시 하나의 이미지에 latest태그와 short hash태그 2개의 태그 생성
5. helm chart의 대상 app은 auto sync를 비활성화할것

---

## 3. RayJob helm chart 생성

1. Chart.yaml
2. values.yaml
3. templates/rayjob.yaml
4. templates/httproute.yaml
