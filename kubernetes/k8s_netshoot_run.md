# 개요
* 쿠버네티스에서 netshoot 실행

# 내용
```sh
kubectl run -it --rm netdebug --image=nicolaka/netshoot --restart=Never -- zsh
```