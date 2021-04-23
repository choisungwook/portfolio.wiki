
# 사용방법
```sh
rsync -azvhr --progesss source destination
```

* -v: verbose 자세한 정보 출력
* -r : 재귀적으로 하위 디렉터리 까지 복사(단 전송시 타임스탬프나 permission을 보존하지 않는다)
* -a : archive mode. -r, -t(타입스탬프 보존), -l (심볼릭 링크 보존), -p(permission 보존), -g(g그룹 보존), -o(소유자 보존 - root 만 가능),  -D(device, special 파일 보존)과 동일하다. 일반적으로 rsync 로 복제시 -a 옵션에 -z 옵션을 추가하면 충분하다.
* -z : 데이타 압축
* -h : human-readable, output numbers in a human-readable format
* --progesss: 진척도

# 참고자료
* https://www.lesstif.com/system-admin/rsync-data-backup-12943658.html
* https://server-talk.tistory.com/4