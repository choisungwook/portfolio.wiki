이 문서는 chrony설정을 설명합니다.

# centos
```sh
yum install chrony -y
cp chrony.conf /etc/chrony.conf # chrony설정파일 복사
systemctl enable chronyd
systemctl restart chronyd
```