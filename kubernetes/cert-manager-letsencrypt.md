# 준비
* 도메인
* 쿠버네티스 클러스터
* cert-manager 설치

<br>

# clusterissue 생성
* 쿠저네티스 전체에 cert-manager 적용

## ClusterIssuer
```yaml
apiVersion: cert-manager.io/v1alpha2
kind: ClusterIssuer
metadata:
  name: nginx-ssl-dev
spec:
  acme:
    # The ACME server URL
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    # Email address used for ACME registration
    email: <your-email>
    # Name of a secret used to store the ACME account private key
    privateKeySecretRef:
      name: nginx-ssl-dev
    # Enable the HTTP-01 challenge provider
    solvers:
      - http01:
          ingress:
            class: nginx
```

## certificate
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nginx-ssl-dev
spec:
  commonName: choilab.xyz
  dnsNames:
    - test.choilab.xyz
  secretName: nginx-ssl-dev
  issuerRef:
    name: nginx-ssl-dev
    kind: ClusterIssuer
```

<br>

# 인증서 적용 예제

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
  labels:
    app: nginx-test
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-test
  template:
    metadata:
      labels:
        app: nginx-test
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        - containerPort: 443
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-test
spec:
  selector:
    app: nginx-test
  ports:
  - port: 80
    targetPort: 80
  - port: 443
    targetPort: 443
  type: NodePort
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-test
  annotations:
    cert-manager.io/cluster-issuer: "<your clusterissuer name>"
spec:
  rules:
  - host: <your domain>
    http:
      paths:
      - pathType: Prefix
        path: "/"
        backend:
          service:
            name: nginx-test
            port:
              number: 80
  tls:
  - hosts:
    - <your domain>
    secretName: <your secret>
    
```


