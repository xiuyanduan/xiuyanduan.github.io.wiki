Some tips learning from "Ansible Up & Running".
The repo of this book [https://github.com/lorin/ansiblebook](https://github.com/lorin/ansiblebook)

# Introduction
> In a way, YAML is to JSON what Markdown is to HTML.

## Installing Ansible
```bash
$ sudo pip install ansible
```

## ansible.cfg
Ansible looks for an ansible.cfg file in the following places, in this order:

1. File specified by the ANSIBLE_CONFIG environment variable 
2. ./ansible.cfg (ansible.cfg in the current directory)
3. ~/.ansible.cfg (.ansible.cfg in your home directory)
4. /etc/ansible/ansible.cfg

# Playbooks:A Beginning
[*web-notls.yml*](https://github.com/lorin/ansiblebook/blob/master/ch02/playbooks/web-notls.yml)
```yaml
---
- name: Configure webserver with nginx
  hosts: webservers
  sudo: True
  tasks:
    - name: install nginx
      apt: name=nginx update_cache=yes
    - name: copy nginx config file
      copy: src=files/nginx.conf dest=/etc/nginx/sites-available/default
    - name: enable configuration
      file: >
        dest=/etc/nginx/sites-enabled/default
        src=/etc/nginx/sites-available/default
        state=link
    - name: copy index.html
      template: src=templates/index.html.j2 dest=/usr/share/nginx/html/index.html mode=0644
    - name: restart nginx
      service: name=nginx state=restarted
```
## YAML truthy and falsey
* YAML truthy

true, True, TRUE, yes, Yes, YES, on, On, ON, y, Y
* YAML falsey

false, False, FALSE, no, No, NO, off, Off, OFF, n, N
## Cowsay
```bash
apt-get install cowsay
```
Disable cowsay be setting the ANSIBLE_NOCOWS environment variable like this:
```bash
$ export ANSIBLE_NOCOWS=1
```
Also add the following in *ansible.cfg* file
```
[defaults]
nocows = 1
```
## Playbooks Are YAML
> Ansible playbooks are written in YAML syntax. YAML is a file format similar in intent to JSON, but generally easier for humans to read and write. Before we go over the playbook, let’s cover the concepts of YAML that are most important for writing playbooks.

the JSON equivalent of [*web-notls.yml*](https://github.com/lorin/ansiblebook/blob/master/ch02/playbooks/web-notls.yml)
```json
[
  {
    "name": "Configure webserver with nginx",
    "hosts": "webservers",
    "sudo": true,
    "task": [
     {
       "name": "Install nginx",
       "apt": "name=nginx update_cache=yes"
     },
     {
       "name": "copy nginx config file",
       "template": "src=files/nginx.conf dest=/etc/nginx/sites-availabe/default"
     },
     {
       "name": "enable configuration",
       "file": "dest=/etc/nginx/sites-enabled/default src=/etc/nginx/sites-available/default state=link"
     },
     {
       "name": "copy index.html",
       "template": "src=templates/index.html.j2 dest=/usr/share/nginx/html/index.html mode=0644"
     },
     {
       "name": "restart nginx",
       "service": "name=nginx state=restarted"
     }
   ]
  }
]
```
# Inventory: Describing Your Servers
## Behavioral Inventory Parameters
Name|Default|Description
---|---|---
ansible_ssh_host|name of host|Hostname or IP address to SSH to
ansible_ssh_port|22|Port to SSH to
ansible_ssh_user|root|User to SSH to
ansible_ssh_pass|*none*|Password to use for SSH authentication
ansible_connection|smart|How Ansible will connect to host
ansible_ssh_private_key_file|*none*|SSH private key to use for SSH authentication
ansible_shell_type|sh|Shell to use for commands
ansible_python_interpreter|*/usr/bin/python*|Pyhton interpreter on host
ansible_*_interpreter|*none*|Like ansible_python_interpreter for other languages