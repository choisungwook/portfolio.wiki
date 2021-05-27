# 폴더 생성
> reference: https://stackoverflow.com/questions/50408059/create-folder-in-jenkins-ui-using-curl/50413959

* 아래 예제는 https://choilab.com/jenkins1도메인에서 test1폴더를 생성
```sh
curl -XPOST -k \
'https://choilab.com/jenkins1/createItem?name=test1&mode=com.cloudbees.hudson.plugins.folder.Folder&from=&json={"name":"test1","mode":"com.cloudbees.hudson.plugins.folder.Folder","from":"","Submit":"OK"}&Submit=OK' \
--user admin:1192f220a80306dbe4a07fe4d9d133dc2f \
-H "Content-Type:application/x-www-form-urlencoded"
```
