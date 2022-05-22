# 개요
command 오버라이딩 해서 디버깅 환경 구성

# 내용
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-demo
  namespace: default
  labels:
    app: debug-demo
spec:
  containers:
  - name: main
    image: "test:v1"
    command:
      - "/usr/bin/env"
    args:
      - "/bin/bash"
      - "-c"
      - "while true;do echo sleep; sleep 2; done"
  restartPolicy: Always
```