```yaml
- name: Enable service httpd, and not touch the state
  ansible.builtin.service:
    name: httpd
    enabled: yes
    state: started
```

<br>

# 참고자료
* https://docs.ansible.com/ansible/latest/collections/ansible/builtin/service_module.html