```title: deploy gitlab by Docker
date: 2016-03-28
tags:
- Docker
- gitlab
---
```
Tested in `Ubuntu 14.04.4 LTS`  `Docker version 1.10.2, build c3959b1`
[https://hub.docker.com/r/gitlab/gitlab-ce/](https://hub.docker.com/r/gitlab/gitlab-ce/)
# get the image of gitlab
```bash
docker pull gitlab/gitlab-ce
```
# run the image
```bash
sudo docker run --detach \
    --hostname gitlab.example.com \
    --publish 443:443 --publish 80:80 --publish 22:22 \
    --name gitlab \
    --restart always \
    --volume /srv/gitlab/config:/etc/gitlab \
    --volume /srv/gitlab/logs:/var/log/gitlab \
    --volume /srv/gitlab/data:/var/opt/gitlab \
    gitlab/gitlab-ce:latest
```
# error 500
If you experience 500 issues that huygens describes when upgrading to 8.6.x you can fix using the following steps:
Start your container as normal, then execute the following steps:
1. `docker exec -it gitlab /bin/bash`
2. `sudo su - gitlab-psql`
3. `export PGHOST="/var/opt/gitlab/postgresql"`
4. `psql gitlabhq_production`
5. `CREATE EXTENSION pg_trgm;`
6. `\q` + `Enter`  *to exit psql*
7. `exit` *back to* `root` *user*
8. `gitlab-rake db:migrate`
9. `gitlab-ctl reconfigure`

Ref: [https://gitlab.com/gitlab-org/omnibus-gitlab/issues/1185#note_4424525](https://gitlab.com/gitlab-org/omnibus-gitlab/issues/1185#note_4424525)
# set sendEmail
```bash
vim /etc/gitlab/gitlab.rb
```
```ruby
gitlab_rails['gitlab_email_from'] = 'yourname@qq.com'
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.qq.com"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_user_name'] = "yourname@qq.com"
gitlab_rails['smtp_password'] = "yourpassword"
gitlab_rails['smtp_domain'] = "smtp.qq.com"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['smtp_tls'] = false
gitlab_rails['smtp_openssl_verify_mode'] = 'peer' # Can be: 'none', 'peer', 'client_once', 'fail_if_no_peer_cert', see http://api.rubyonrails.org/classes/ActionMailer/Base.html
#gitlab_rails['smtp_ca_path'] = "/etc/ssl/certs"
#gitlab_rails['smtp_ca_file'] = "/etc/ssl/certs/ca-certificates.crt"

```
ensure `gitlab_rails['gitlab_email_from']` is equal to `gitlab_rails['smtp_user_name']`
