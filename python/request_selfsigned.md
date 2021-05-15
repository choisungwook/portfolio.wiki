# 문제원인
* self-sisgned인증서를 사용하면 request https 요청이 거절된다.
```sh
SubjectAltNameWarning: XXXX has no `subjectAltName`, falling back to check for a `commonName` for now. This feature is being removed by major browsers and deprecated by RFC 2818.
```

<br>

# 해결
* 파이썬 ca를 관리하는 cacert.pem에 self-signed 인증서를 등록한다.

> 윈도우는 파이썬 설치경로에 설정된 cacert.pem을 공유한다.
* linux: venv경로/lib/python3.6/site-packages/certifi/cacert.pem
* window: 파이썬 설치경로\Lib\site-packages\certifi\cacert.pem
