# 개요
특정파일에 대해 EOF를 강제로 lf로 교체

<br>

# 방법
* .gitattributes파일 생성
```sh
# 2010
*.txt -crlf

# 2020
*.txt text eol=lf 
```


# 참고자료
* https://stackoverflow.com/questions/2517190/how-do-i-force-git-to-use-lf-instead-of-crlf-under-windows