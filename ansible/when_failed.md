# 개요
* 조건이 만족하면 강제로 에러발생

# 예제

```python
- name: Check if Kubernetes has already been initialized.
  stat:
    path: /etc/kubernetes/admin.conf
  register: kubernetes_adminconf
  failed_when: kubernetes_adminconf.stat.exists
```