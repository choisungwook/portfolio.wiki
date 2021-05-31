# 개요
* nexus helm 사용 메뉴얼

<br>

# 준비
* 동적 프로비저닝

<br>

# 저장소 추가
```sh
# helm repo add sonatype https://sonatype.github.io/helm3-charts/
# helm repo update
```

<br>

# override_values.yaml
* ingress 활성화
  * ingress.hostRepo: 도메인주소
* ingress subpath 변경
  * nexus.env: NEXUS_CONTENT
  * ingress.hostPath: NEXUS_CONTENT에 설정한 값으로 변경
* docker
  * helm nexus에서는 docker ingress설정이 필수
```yaml
nexus:
  docker:
    enabled: true
    registries:
      - port: 5000
        host: docker.choilab.com
        secretName: docker-ssl
  env:
  - name: NEXUS_CONTEXT
    value: nexus
  livenessProbe:
    path: /nexus
  readinessProbe:
    path: /nexus

ingress:
  enabled: true
  annotations:
    kubernetes.io/ingress.class: nginx
  hostPath: /nexus
  hostRepo: choilab.com
  tls:
    - hosts:
      - docker.choilab.com
service:
  serviceType: NodePort
```

# 설치
```sh
# kubectl create ns nexus
# helm install -n nexus nexus -f override_values.yaml sonatype/nexus-repository-manager
```