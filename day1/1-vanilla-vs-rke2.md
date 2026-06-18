# Vanilla K8s(Kubespray) vs RKE2 — 설치·관리 관점 비교

---

## 1. 비교 관점

|             | **Kubespray**              | RKE2                |
| ----------- | -------------------------- | ------------------- |
| 설치 방식   | **Ansible 기반 풀 자동화** | 번들 배포판(distro) |
| 배포 종류   | **업스트림(vanilla) k8s**  | RKE2 distro         |
| 자동화 수준 | 높음                       | 높음                |

> 핵심: **Kubespray vs RKE2 = "업스트림을 Ansible로 자동 조립" vs "보안 강화 배포판을 단일 바이너리로 배포"** 의 대결입니다. 둘 다 HA·에어갭·업그레이드를 자동화하므로, 진짜 차이는 **유연성/벤더중립 vs 통합/보안기본** 으로 갈립니다.

---

## 2. 두 방식의 본질

```mermaid
flowchart LR
  subgraph KS["Kubespray"]
    ctl["Ansible 컨트롤 노드<br/>(inventory + playbook)"]
    ctl -->|SSH| n1["node 1 (upstream k8s)"]
    ctl -->|SSH| n2["node 2"]
    ctl -->|SSH| n3["node 3"]
  end
  subgraph RK["RKE2"]
    b["단일 바이너리 + systemd"]
    b --> s1["server (embedded etcd)"]
    b --> s2["server"]
    b --> a1["agent"]
  end
```

- **Kubespray**: Ansible 컨트롤 노드에서 inventory와 playbook으로 각 노드에 **업스트림 k8s 컴포넌트(내부적으로 kubeadm 사용)** 와 CNI·애드온을 설치. 순정 k8s를 받음.
- **RKE2**: 각 노드에서 단일 바이너리(설치 스크립트)를 systemd 서비스로 기동. containerd·embedded etcd·CNI·CoreDNS·ingress가 **번들**로 함께 들어옴.

---

## 3. 설치·운영 흐름 비교

### Kubespray

```bash
# 1) Ansible 컨트롤 노드 준비 + 모든 노드 SSH 키 배포
git clone https://github.com/kubernetes-sigs/kubespray
pip install -r requirements.txt

# 2) inventory 작성 (kube_control_plane / etcd / kube_node 그룹)
cp -r inventory/sample inventory/mycluster
# inventory/mycluster/hosts.yaml 편집

# 3) 변수 설정 (k8s 버전, CNI, 런타임, 애드온 ...) - group_vars/

# 4) 클러스터 배포 (멱등)
ansible-playbook -i inventory/mycluster/hosts.yaml cluster.yml -b

# Day2: 스케일/업그레이드/제거
ansible-playbook ... scale.yml            # 노드 추가
ansible-playbook ... upgrade-cluster.yml  # 버전 업그레이드
ansible-playbook ... remove-node.yml      # 노드 제거
```

### RKE2

```bash
# server(첫 컨트롤플레인)
curl -sfL https://get.rke2.io | sh -
systemctl enable --now rke2-server

# 추가 server/agent: config.yaml에 server/token 지정 후
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE=agent sh -
systemctl enable --now rke2-agent

# 업그레이드: 바이너리 교체 또는 system-upgrade-controller(선언적)
```

> Kubespray는 **Ansible/SSH 숙련 + 변수 설계**가 전제, RKE2는 **systemd + config.yaml** 만으로 충분합니다.

---

## 4. 핵심 비교표

| 항목             | Kubespray (vanilla k8s)                             | RKE2                                      |
| ---------------- | --------------------------------------------------- | ----------------------------------------- |
| 자동화 수단      | **Ansible playbook + inventory**                    | 단일 바이너리 + systemd                   |
| 산출물           | **순정 업스트림 k8s**                               | RKE2 distro(번들)                         |
| 컨테이너 런타임  | **선택**(containerd/CRI-O)                          | containerd 내장                           |
| CNI              | **자유 선택**(Calico/Cilium/Flannel/kube-router...) | 번들(기본 Canal, Cilium/Calico 옵션)      |
| etcd/제어플레인  | stacked 또는 external etcd, 직접 구성               | **embedded etcd 자동 쿼럼**               |
| API HA           | LB 직접(노드 로컬 nginx/haproxy 옵션 또는 외부 LB)  | 등록 주소(VIP/LB) 필요                    |
| 구성 모델        | **방대한 Ansible 변수**(최대 제어)                  | config.yaml(의견 있는 기본값)             |
| 유연성           | **매우 높음**(거의 모든 것 선택)                    | 중간(번들 + 일부 교체/비활성)             |
| 보안 하드닝      | 직접(변수로 일부 지원)                              | **CIS/FIPS 기본 강화**                    |
| 업그레이드       | `upgrade-cluster.yml`(버전별 순차)                  | 바이너리 교체 / system-upgrade-controller |
| 스케일           | `scale.yml`/`remove-node.yml`                       | 토큰으로 join/leave                       |
| 에어갭           | 지원(오프라인 변수·미러)                            | 공식 tarball + 이미지 번들                |
| 운영 전제        | **Ansible·SSH 숙련**                                | systemd 기본                              |
| 생태계           | CNCF 커뮤니티(벤더 중립)                            | SUSE/Rancher(Fleet·Rancher 연계)          |
| 멀티 배포 동일성 | 인벤토리로 다수 클러스터 재현                       | 스크립트/IaC로 재현                       |

---

## 5. 차원별 상세

### 5.1 유연성 vs 통합

- **Kubespray**: CNI·런타임·애드온·커널 파라미터까지 **변수로 거의 모두 선택**. 업스트림 순정이라 특정 기능/버전을 자유롭게 조합. 대신 **변수 표면이 방대**해 "무엇을 어떻게 설정할지"를 운영자가 더 많이 결정·검증해야 함.
- **RKE2**: containerd·etcd·CNI·인증서·ingress를 **검증된 조합으로 번들**. 결정할 게 적어 빠르고 일관적이지만, 배포판의 선택을 수용(일부만 교체/비활성).

### 5.2 벤더 중립 vs 생태계 정렬

- **Kubespray**: CNCF 커뮤니티 프로젝트, **순정 업스트림 + 벤더 중립**. 특정 벤더에 묶이지 않음.
- **RKE2**: SUSE/Rancher 배포판. CNCF 인증이지만 **Rancher/Fleet 생태계와 정렬**(멀티클러스터 관리·UI 업그레이드 등 이점, 동시에 생태계 친화).

### 5.3 업그레이드·운영

- **Kubespray**: `upgrade-cluster.yml`로 **버전별 순차 업그레이드**(스킵 불가, 단계적). Ansible 멱등성으로 재현성↑, 단 대규모에선 플레이북 실행 시간·검증 부담.
- **RKE2**: 바이너리 교체 또는 **system-upgrade-controller**(클러스터 내 선언적 롤링), Rancher 연동 시 UI 일괄. 운영 단순.

### 5.4 운영 전제·학습 곡선

- **Kubespray**: **Ansible·SSH·인벤토리 설계** 역량 필요. IaC/자동화 팀이 있으면 강력.
- **RKE2**: systemd·config.yaml 수준이면 충분 → 진입 장벽 낮음.

---

## 6. 선택 가이드

### Kubespray가 유리한 경우

- **순정 업스트림 k8s**가 요구사항(특정 업스트림 기능/버전, 벤더 중립).
- CNI·런타임·애드온을 **세밀하게 통제**하고 싶음.
- 이미 **Ansible 기반 IaC** 운영 체계가 있고 다양한 환경(멀티 OS/클라우드/베어메탈)을 동일 인벤토리로 재현.
- 특정 벤더 배포판에 묶이고 싶지 않음.

### RKE2가 유리한 경우

- **보안 컴플라이언스(CIS/FIPS/STIG)** 가 요구사항.
- 설치·HA·업그레이드를 **최대한 단순·일관**하게, 빠르게.
- **Rancher/Fleet** 로 다중 클러스터를 관리하거나 그 생태계를 활용.
- Ansible 운영 역량보다 **systemd 기반 단순 운영**을 선호.

---

## 7. 요약

- **Kubespray vs RKE2**는 둘 다 HA·에어갭·업그레이드를 자동화하는 프로덕션 도구입니다.
- **Kubespray** = Ansible로 **순정 업스트림 k8s**를 최대 유연성·벤더 중립으로 자동 조립. 대신 **변수 표면이 크고 Ansible 운영 역량**이 필요.
- **RKE2** = 보안 강화 배포판을 **단일 바이너리로 통합·단순** 배포. 대신 배포판 결정을 수용하고 **SUSE/Rancher 생태계**와 정렬.
- 선택축: **유연성·벤더중립(Kubespray)** vs **통합·보안기본·운영단순(RKE2)**.

> 한 줄 결론: 순정 업스트림을 세밀히 통제하고 Ansible IaC로 다양한 환경을 동일하게 재현해야 하면 **Kubespray**, 운영 단순성·Rancher 생태계가 중요하면 **RKE2**. 본 과정의 온프레미스·보안·멀티클러스터(common/dev/stg/prd) 맥락에서는 RKE2가 기본값으로 적합하지만, 벤더 중립·세밀 제어가 핵심 요건이면 Kubespray가 강력한 대안입니다.
