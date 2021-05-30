# 개요
argocd cli 컨테이너에서 argocd 서버 로그인

<br>

# 아이디/비밀번호 로그인
> 참고자료: https://argoproj.github.io/argo-cd/user-guide/commands/argocd_login/

```sh
argocd login [argocd-server 주소] --username admin --password [admin password]
```

<br>

# 액세스토큰 로그인

## admin 액세스토큰 생성
> 참고자료: https://argoproj.github.io/argo-cd/user-guide/commands/argocd_account_generate-token/

```sh
argocd account generate-token --account admin
```

![](https://github.com/choisungwook/portfolio/blob/master/wikiimgs/argocd_token.png)

## 로그인
> 참고자료: https://argoproj.github.io/argo-cd/user-guide/commands/argocd_login/

```sh
argocd login [argocd-server 주소] --auth-token [토큰]
```
