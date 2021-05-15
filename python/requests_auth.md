# 개요
* requests패키지에서 bearer 토큰 설정

<br>

# 상세내용
```python
import requests
# from requests.structures import CaseInsensitiveDict

url = "https://reqbin.com/echo/get/json"

# headers = CaseInsensitiveDict()
headers = {}
headers["Accept"] = "application/json"
headers["Authorization"] = "Bearer {token}"

resp = requests.get(url, headers=headers)
```

<br>

# 참고자료
* [1] https://reqbin.com/req/python/5k564bhv/get-request-with-bearer-token-authorization-header