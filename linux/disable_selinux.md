# 개요
* selinux 비활성화

<br>

# 상세내용
/etc/selinux/config파일 수정

```sh
sed -i 's/SELINUX=enforcing/SELINUX=permissive/g' /etc/selinux/config
setenforce permissive
```

<br>