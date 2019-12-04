# 1. 搭建gitlab
```
docker run --name=gitlab -e TZ='Asia/Shanghai' \
--env GITLAB_OMNIBUS_CONFIG="external_url 'http://192.168.0.95:81';nginx['listen_port']=81;gitlab_rails['gitlab_shell_ssh_port']=2222" \
-v /home/dockerdata/gitlab/config:/etc/gitlab \
-v /home/dockerdata/gitlab/data:/var/opt/gitlab \
-v /home/dockerdata/gitlab/logs:/var/log/gitlab \
-p 81:81 -p 443:443 -p 2222:22 twang2218/gitlab-ce-zh:11.1 
```

gitlab默认安装好的账户名是:root,密码是可以重置的

# 2.jenkins
```
chown -R 1000:1000 /dockerdata/myjenkins/jenkins_home

docker run --name myjenkins -e TZ="Asia/Shanghai" -p 8080:8080 -p 50000:50000 -v /dockerdata/myjenkins/jenkins_home:/var/jenkins_home jenkins
```

更新jenkins版本
docker cp /dockerdata/jenkins/war/jenkins.war 4cd13f52d1db:/usr/share/jenkins/

# 3.nginx 
docker run --name mynginx -v /home/dockerdata/mynginx/config/nginx.conf/nginx.conf:/etc/nginx/nginx.conf -p 8082:8082 -p 8083:8083 -d nginx

# 4.redis 
docker run -itd --name myredis -p 6379:6379 -v /dockerdata/myredis/data:/data redis:4.0 redis-server --appendonly yes --requirepass '123456'

密码：123456
