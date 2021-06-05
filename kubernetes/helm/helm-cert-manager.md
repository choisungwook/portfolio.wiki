
# 준비

## helm repo 추가
```sh
helm repo add jetstack https://charts.jetstack.io
helm repo update
```

## override_values.yml 설정
```yaml
installCRDs: true
extraArgs:
  - --dns01-recursive-nameservers-only
  - --dns01-recursive-nameservers=8.8.8.8:53
```

<br>

# 설치
```sh
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  -f override_values.yml
  # --version v1.3.1 \
```

# 참고자료
* [공식문서](https://cert-manager.io/docs/installation/kubernetes/)
