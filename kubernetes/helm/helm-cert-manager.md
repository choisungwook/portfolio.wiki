
# 준비
```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

<br>

# 설치
```sh
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.3.1 \
  --set installCRDs=true
```

# 참고자료
* [공식문서](https://cert-manager.io/docs/installation/kubernetes/)
