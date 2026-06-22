# 1일차 실습

## 사전 준비

### VPN
[VPN 연결 가이드](https://docs.baynex.kr/vpn/windows_vpn/)
- google 계정 로그인 필요
### MobaXterm Download
[MobaXterm Download](https://mobaxterm.mobatek.net/download-home-edition.html)
## 환경

VirtualBox에 다음과 같은 스펙의 VM 생성

> CPU: 8 core  
> Memory: 24GB  
> Disk: 300GB  
> Network: Host Network  
> OS: Ubuntu 24.04  
> Hostname: student-x  
> user: ubuntu

## 기본 작업

Swap 제거

```bash
sudo swapoff -a
```

ufw 비활성화

```bash
sudo systemctl disable ufw --now
```

Enable modeprobe

```bash
sudo modprobe ip_vs
sudo modprobe ip_vs_rr
sudo modprobe ip_vs_wrr
sudo modprobe ip_vs_sh
sudo modprobe nf_conntrack
```

Increase fsnotify watcher values

```bash
sudo vi /etc/sysctl.conf

###
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 8192
fs.inotify.max_queued_events = 16384
###

sudo sysctl --system
```

Disable systemd-resolved

```bash
sudo systemctl disable systemd-resolved --now
sudo rm /etc/resolv.conf

sudo tee /etc/resolv.conf > /dev/null <<EOF
nameserver 8.8.8.8
EOF

sudo systemctl mask systemd-resolved
```

DNS 확인

```
cat /etc/resolv.conf
nslookup google.com
```

## RKE2 설치

package 설치

```sh
sudo mkdir -p /etc/rancher/rke2
```

config 설정

```sh
sudo vi /etc/rancher/rke2/config.yaml
```

```yaml
kube-proxy-arg:
  - proxy-mode=ipvs
  - ipvs-strict-arp=true
disable:
  - rke2-ingress-nginx
```

registry 설정

```sh
sudo vi /etc/rancher/rke2/registries.yaml
```

```yaml
mirrors:
  "*":
    endpoint:
      - "https://registry.baynex.kr"
```

rke2 설치

```sh
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION="v1.35.5+rke2r2" sudo sh -

sudo systemctl enable rke2-server
sudo systemctl start rke2-server
sudo systemctl status rke2-server
```

kubeconfig 설정

```sh
mkdir -p ~/.kube
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config

sudo ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

(optional) alias 및 자동완성 설정
```sh
sudo apt update  
sudo apt install -y bash-completion

cat <<'EOF' >> ~/.bashrc

# kubectl alias
alias k='kubectl'

# kubectl completion
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
EOF

source ~/.bashrc
```

## Helm 설치

```sh
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4

chmod 700 get_helm.sh

./get_helm.sh
```

## Rancher (GUI) 설치

cert-manager

```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm upgrade --install cert-manager jetstack/cert-manager \
--namespace cert-manager \
--create-namespace \
--set crds.enabled=true
```

rancher

```sh
helm repo add rancher-prime https://charts.rancher.com/server-charts/prime
helm repo update rancher-prime

helm upgrade --install rancher rancher-prime/rancher \
  --namespace cattle-system \
  --create-namespace \
  --set hostname=rancher.student-xx.mlops.baynex.kr \
  --set bootstrapPassword=admin123 \
  --set networkExposure.type=none \
  --version 2.14.2
```

Ingress 설치를 disable했으므로 실제 UI는 Nginx Gateway Fabric 설치 후 확인 가능
## NFS Server 설치

package 설치

```sh
sudo apt update && sudo apt install -y nfs-common nfs-kernel-server
```

nfs 설정

```sh
sudo mkdir -p /data/nfs  
sudo chown -R nobody:nogroup /data/nfs  
sudo chmod 0777 /data/nfs

echo "/data/nfs *(rw,sync,no_subtree_check,no_root_squash)" | sudo tee -a /etc/exports

# 적용
sudo exportfs -rav  
sudo systemctl enable --now nfs-kernel-server  
sudo systemctl restart nfs-kernel-server

# 확인
sudo exportfs -v  
showmount -e localhost
```

mount test

```sh
sudo mkdir -p /mnt/nfs-test  
sudo mount -t nfs {VM IP}:/data/nfs /mnt/nfs-test

echo "nfs test from rke2 node" | sudo tee /mnt/nfs-test/test.txt  
cat /mnt/nfs-test/test.txt  
ls -l /data/nfs

# mount 해제
sudo umount /mnt/nfs-test
```
## NFS CSI Driver 설치

helm repo 추가

```sh
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts  

helm repo update
```

csi-driver-nfs 설치

```sh
helm upgrade --install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --namespace kube-system \
  --version 4.13.2 \
  --set kubeletDir=/var/lib/kubelet
```

storageclass 생성

```sh
cat <<'EOF' > nfs-storageclass.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: nfs.csi.k8s.io
parameters:
  server: {VM IP}
  share: /data/nfs
  # subDir: ${pvc.metadata.namespace}/${pvc.metadata.name}
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
EOF
```

storageclass 적용 및 확인

```sh
kubectl apply -f nfs-storageclass.yaml
kubectl get sc
```

storageclass pvc test

```sh
cat <<'EOF' > nfs-pvc-test.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc-test
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 1Gi
EOF
```

적용
```sh
kubectl apply -f nfs-pvc-test.yaml
```

확인

```
kubectl get pvc
NAME           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
nfs-pvc-test   Bound    pvc-1de6e4d8-d3ad-41ec-9e3c-fb7fc4d3caa0   1Gi        RWX            nfs-csi        <unset>                 4s
```

storageclass pod pvc mount test

```sh
cat <<'EOF' > nfs-test-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nfs-test-pod
spec:
  containers:
    - name: app
      image: busybox:latest
      command:
        - sh
        - -c
        - |
          echo "hello from nfs csi" > /data/hello.txt
          sleep 3600
      volumeMounts:
        - name: nfs-vol
          mountPath: /data
  volumes:
    - name: nfs-vol
      persistentVolumeClaim:
        claimName: nfs-pvc-test
EOF
```

적용
```sh
kubectl apply -f nfs-test-pod.yaml
```

확인

```sh
kubectl exec -it nfs-test-pod -- cat /data/hello.txt

# 결과
hello from nfs csi
```

test resource 삭제

```sh
kubectl delete pod nfs-test-pod
kubectl delete pvc nfs-pvc-test
```

## MetalLB 설치

```bash
helm repo add metallb https://metallb.github.io/metallb
helm repo update metallb
helm search repo metallb
```

```bash
helm upgrade metallb metallb/metallb \
  --version 0.16.1 \
  --install \
  --namespace metallb-system \
  --create-namespace

watch kubectl get all -n metallb-system
```

```bash
cat << EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: ippool
  namespace: metallb-system
spec:
  addresses:
  - "192.168.2.1xx/32"
  autoAssign: true
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
spec:
  ipAddressPools:
  - ippool
  interfaces:
  - eth0
EOF
```

## NGINX Gateway Fabric 설치

```bash
# Gateway API 표준 CRD 설치
kubectl kustomize https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard | kubectl apply -f -

# Gateway Fabric 컨트롤러 설치
helm upgrade --install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
    --create-namespace \
    -n nginx-gateway \
    --version 2.6.3
```

확인

```sh
kubectl get pod -n nginx-gateway
```


## Gateway 생성

선행 - https 관련 자체 인증서 생성

student-xx에 각자 번호 입력 필요
```sh
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /tmp/rancher-ngf.key \
  -out /tmp/rancher-ngf.crt \
  -subj "/CN=*.student-xx.mlops.baynex.kr" \
  -addext "subjectAltName=DNS:*.student-xx.mlops.baynex.kr,DNS:rancher.student-xx.mlops.baynex.kr"

kubectl -n nginx-gateway create secret tls rancher-ngf-tls \
  --cert=/tmp/rancher-ngf.crt \
  --key=/tmp/rancher-ngf.key \
  --dry-run=client -o yaml | kubectl apply -f -
```

---

student-xx에 각자 번호 입력 필요
```sh
cat << 'EOF' | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      hostname: "*.student-xx.mlops.baynex.kr"
      allowedRoutes:
        namespaces:
          from: All

    - name: https
      port: 443
      protocol: HTTPS
      hostname: "*.student-xx.mlops.baynex.kr"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: rancher-ngf-tls
      allowedRoutes:
        namespaces:
          from: All
EOF
```

## Rancher Httproute 생성
student-xx에 각자 번호 입력 필요
```sh
cat << 'EOF' | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: rancher
  namespace: cattle-system
spec:
  parentRefs:
    - name: nginx-gateway
      namespace: nginx-gateway
      sectionName: http
    - name: nginx-gateway
      namespace: nginx-gateway
      sectionName: https
  hostnames:
    - rancher.student-xx.mlops.baynex.kr
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: rancher
          port: 80
EOF
```

Rancher UI 접속 확인
- `https://rancher.student-xx.mlops.baynex.kr`

---

[목차로 돌아가기](./training-day1.md)
