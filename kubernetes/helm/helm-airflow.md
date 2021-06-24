
# 개요
* airflow helm 설치
> helm chart githbub: https://github.com/apache/airflow/tree/main/chart


<br>

# helm repo add
```sh
kubectl create namespace airflow
helm repo add apache-airflow https://airflow.apache.org
helm repo update
```

<br>

# helm override_values.yaml 파일 생성
* webserver node포트로 변경
* 샘플 import
* 관리자 계정과 비밀번호 설정
```yaml
webserver:
  resources:
    limits:
      cpu: 1
      memory: 1Gi
    requests:
      cpu: 1
      memory: 1Gi
  service:
    type: NodePort
extraEnv: |
  - name: AIRFLOW__CORE__LOAD_EXAMPLES
    value: 'True'
username: admin
password: admin123
```

<br>

# helm 설치
```sh
helm install -n airflow -f override_values.yaml airflow apache-airflow/airflow 
```

<br>

# 웹 대시보드 접속
* 샘플이 임포트되어야 정상

![](https://github.com/choisungwook/portfolio/blob/master/wikiimgs/airflow_webserver_dashboard.png)

# 참고자료
* https://youtu.be/GDOw8ByzMyY