# 개요
* 쿠버네티스 컨테이너에서 사용자가 입력한 쉘명령어를 stdout으로 출력

<br>

# 사용방법
```yaml
contianers:
  env:
  - name: USER_INPUT
    value: >-
    Echo "$(history 1)" >> /proc/1/fd/1
```
