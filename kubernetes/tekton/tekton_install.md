
# 설치
kubectl apply명령어로 쉽게 설치할 수 있습니다. 리소스 버전은 텍톤 공식설치문서를 참고하시면 됩니다.

```sh
kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
```

# tekton-cli 설치
tekton-cli는 텍톤 리소스를 제어하는 명령어입니다.

```sh
# Get the tar.xz
curl -LO https://github.com/tektoncd/cli/releases/download/v0.17.1/tkn_0.17.1_Linux_x86_64.tar.gz
# Extract tkn to your PATH (e.g. /usr/local/bin)
sudo tar xvzf tkn_0.17.1_Linux_x86_64.tar.gz -C /usr/local/bin/ tkn
```

# tekton 대시보드 설치
```sh
kubectl apply --filename https://storage.googleapis.com/tekton-releases/dashboard/latest/tekton-dashboard-release.yaml
```

# 참고자료
* [1] 텍톤 설치문서: https://tekton.dev/docs/getting-started/
* [2] 텍톤 대시보드 설치문서: https://github.com/tektoncd/dashboard/blob/main/docs/install.md