
# 개요
* 쿠버네티스 인증서 갱신

<br>

# 쿠버네티스 인증서 백업
```sh
cp -r /etc/kubernetes ~/backups
```

<br>

# 쿠버네티스 인증서 갱신
```sh
kubeadm alpha certs renew all
```

<br>

# 쿠버네티스 인증서 갱신 확인
```sh
kubeadm alpha certs check-expiration
```

<br>

# kubeconfig 복사
```sh
cp /etc/Kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
chmod 777 $HOME/.kube/config
```
