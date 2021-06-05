# 개요
* network 테스트용 template

<br>

# pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: network-test
  labels:
    name: network-test
spec:
  containers:
  - name: network-test
    image: praqma/network-multitool
    resources:
      limits:
        memory: "128Mi"
        cpu: "200m"
    ports:
      - containerPort: 80
---