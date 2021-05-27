# 폴더 생성
> reference: https://stackoverflow.com/questions/50408059/create-folder-in-jenkins-ui-using-curl/50413959

* 아래 예제는 https://choilab.com/jenkins1도메인에서 test1폴더를 생성
```sh
curl -XPOST -k \
'https://choilab.com/jenkins1/createItem?name=test1&mode=com.cloudbees.hudson.plugins.folder.Folder&from=&json={"name":"test1","mode":"com.cloudbees.hudson.plugins.folder.Folder","from":"","Submit":"OK"}&Submit=OK' \
--user admin:1192f220a80306dbe4a07fe4d9d133dc2f \
-H "Content-Type:application/x-www-form-urlencoded"
```

# 잡 생성

## 폴더에 파이프라인 유형 잡 생성
> reference: https://gist.github.com/stuart-warren/7786892

```sh
curl -k -XPOST \
'http://choilab.com/jenkins1/job/today5-1-1/createItem?name=try1' \
--data-binary @config.xml \
-H "Content-Type:text/xml" \
--user admin:<access token>
```
