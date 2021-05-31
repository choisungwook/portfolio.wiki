# ingress 설정
```yaml
controller:
  image: "choisunguk/jenkins"
  tag: "v5"
  serviceType: ClusterIP
  jenkinsUriPrefix: "/jenkins1"
  installPlugins: []

  ingress:
    enabled: true
    hostName: "choilab.com"
    path: "/jenkins1"
```

<br>

# docker.sock 마운트
```yaml
controller:
  image: "choisunguk/jenkins"
  tag: "v5"
  serviceType: ClusterIP
  jenkinsUriPrefix: "/jenkins1"
  installPlugins: []

  ingress:
    enabled: true
    hostName: "choilab.com"
    path: "/jenkins1"

persistence:
  volumes:
  - name: docker-sock
    hostPath:
      type: Socket
      path: /var/run/docker.sock
  mounts:
  - mountPath: /var/run/docker.sock
    name: docker-sock
```
