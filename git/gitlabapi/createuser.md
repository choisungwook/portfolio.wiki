# 개요
* admin 액세스 토큰만 계정을 생성할 수 있다.
* 디폴트 설정은 이메일 인증이 활성화되어 있다. 이메일 인증이 필요없으면 비활성화 한다.
> 이메일 인증 공식문서: https://docs.gitlab.com/ee/user/upgrade_email_bypass.html

<br>

# request
> 공식문서: https://docs.gitlab.com/ee/api/users.html#user-creation
* HTTP POST메소드

```
POST /users
```

* body

```json
{
    "username": "test17",
    "name": "test17@test.com",
    "email": "test17@test.com",
    "password": "password1234",
    "skip_confirmation": true
}
```
