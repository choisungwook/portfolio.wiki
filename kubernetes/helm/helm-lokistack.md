- [개요](#개요)
- [준비](#준비)
- [helm repo 추가](#helm-repo-추가)
- [loki-stack 설치](#loki-stack-설치)
  - [override_values.yaml 파일 생성](#override_valuesyaml-파일-생성)
  - [helm 설치](#helm-설치)
  - [grafana 비번](#grafana-비번)
- [참고자료](#참고자료)

# 개요
* loki stack(loki, plume, grafana) helm 설치 

<br>

# 준비
* cert-manager
  
<br>

# helm repo 추가
```sh
helm repo add loki https://grafana.github.io/loki/charts
helm repo update
```

<br>

# loki-stack 설치
## override_values.yaml 파일 생성
```yaml
grafana:
  enabled: true
  ingress:
    enabled: true
    annotations:
      kubernetes.io/ingress.class: nginx
      kubernetes.io/tls-acme: "true"
      cert-manager.io/issuer: "loki-prodissuser"
    hosts:
      - grafana.choilab.xyz
    tls:
      - secretName: grafana-ingress-tls
        hosts:
          - grafana.choilab.xyz

loki:
  persistence:
    enabled: true
  ingress:
    enabled: true
    annotations:
      kubernetes.io/ingress.class: nginx
      kubernetes.io/tls-acme: "true"
      cert-manager.io/issuer: "loki-prodissuser"
    hosts:
    - host: loki.choilab.xyz
      paths: ["/"]
    tls: 
    - secretName: loki-ingress-tls
      hosts:
        - loki.choilab.xyz
```

## helm 설치
```sh
helm install -n loki --create-namespace -f override_values.yaml loki-stack loki/loki-stack
```

## grafana 비번
```sh
kubectl get secret --namespace loki loki-stack-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

<br>

# 참고자료
* [1] loki helm 공식 설치 메뉴얼: https://grafana.github.io/loki/charts/
* [2] aws china: https://aws.amazon.com/cn/blogs/china/from-elk-efk-to-plg-implement-in-eks-a-container-logging-solution-based-on-promtail-loki-grafana/