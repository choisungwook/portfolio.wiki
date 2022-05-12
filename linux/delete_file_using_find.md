# 개요
* find 명령어로 하루전 파일 삭제

# 내용
```sh
# 검색
find /data/* -mmin +((60*24)) -ls
# 삭제
find /data/* -mmin +((60*24)) -delete
```