
# 덮어쓰기

```yaml
- name: Copy the join command to server location
  copy: 
    src: join-command
    dest: /home/vagrant/join-command.sh
    mode: 0755
```

<br>

# 파일이 없을때만 복사

```yaml
- name: Check if Kubernetes has already been initialized.
  stat:
    path: /etc/kubernetes/admin.conf
  register: kubernetes_adminconf

- name: Copy the join command to server location
  copy: 
    src: join-command
    dest: /home/vagrant/join-command.sh
    mode: 0755
  when: not kubernetes_adminconf.stat.exists
```