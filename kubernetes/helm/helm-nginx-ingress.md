# 준비
## helm repo 추가
```sh
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

# override_values.yml 파일 생성
```yaml
controller:
  service:
    type: LoadBalancer
```

<br>

# 설치
```
helm install --create-namespace -n nginx-ingress -f override_values.yml nginx-ingress ingress-nginx/ingress-nginx
```


<br>

# 참고자료
* [공식helm](https://github.com/kubernetes/ingress-nginx/tree/master/charts/ingress-nginx)
