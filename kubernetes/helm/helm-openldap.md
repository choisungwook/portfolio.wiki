# 개요
* openldap helm 설치

<br>

# 문제
* openldap은 docker image만 공식?지원하고 helm은 미지원
* 인터넷상에 배포되는 helm차트는 공식 docker image를 가지고 커스터마이징한 것
* 자료조사 결과 https://github.com/jp-gouin/helm-openldap 을 사용하기로 결정

<br>

# helm repo 추가
```sh
helm repo add helm-openldap https://jp-gouin.github.io/helm-openldap/
helm repo update 
```

<br>

# override_values.yaml파일 추가
* https 비활성화
* replicas를 1개
```yaml
replicaCount: 1
env:
  LDAP_ORGANISATION: "choilab"
  LDAP_DOMAIN: "choilab.xyz"
  LDAP_TLS: "false"

phpldapadmin:
  ingress:
    hosts:
    - phpldapadmin.choilab.xyz

adminPassword: password
configPassword: password

customLdifFiles:
  initial-ous.ldif: |-
    dn: ou=People,dc=ssotest,dc=staging,dc=talkingquickly,dc=co,dc=uk
    objectClass: organizationalUnit
    ou: People

    dn: ou=Group,dc=ssotest,dc=staging,dc=talkingquickly,dc=co,dc=uk
    objectClass: organizationalUnit
    ou: Group
```

<br>

# helm install
```sh
helm install -n ldap --create-namespace -f override_values.yaml ldap  helm-openldap/openldap-stack-ha
```

<br>

# 참고자료
* https://www.talkingquickly.co.uk/installing-keycloak-kubernetes-helm