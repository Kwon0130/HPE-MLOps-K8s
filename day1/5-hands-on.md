# 1일차 실습

## 환경

VirtualBox에 다음과 같은 스펙의 VM 생성

> CPU: x core  
> Memory: 24GB  
> Disk: 200GB  
> Network: Host Network  
> OS: Ubuntu 24.04  
> Hostname: hpe-train-xx  
> user: mlops

## 기본 작업

Swap 제거

```bash
sudo swapoff -a
```

Passwordless sudo (Optional)

```bash
sudo vi /etc/sudoers

# Add this line in end of file
mlops   ALL=NOPASSWD: ALL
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
nameserver 192.168.0.25
nameserver 8.8.8.8
nameserver 8.8.4.4
EOF

sudo systemctl mask systemd-resolved
sudo reboot now
```

## RKE2 설치

## NFS Server 설치

## NFS CSI Driver 설치

## MetalLB 설치

> note: VirtualBox의 VM에 설치가 되므로 IPPool 구성은 생략

## NGINX Gateway Fabric 설치

---

[목차로 돌아가기](./training-day1.md)
