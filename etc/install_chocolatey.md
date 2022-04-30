# 개요
* windows10에 chocolatey설치

# 설치방법
* 관리자권한으로 파워쉘 실행
* 설치 명령어 실행
```sh
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```