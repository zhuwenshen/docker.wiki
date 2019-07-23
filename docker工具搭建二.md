# 1. 搭建gitlab
docker run --rm --name gitlab -d -v /dockerdata/gitlab/config:/etc/gitlab -v /dockerdata/gitlab/repo:/var/opt/gitlab  -v /dockerdata/gitlab/log:/var/log/gitlab  -p 23:22 -p  7998:80 -p 8443:433  gitlab/gitlab-ce:latest

gitlab默认安装好的账户名是:root,密码是可以重置的

# 2.jenkins
chown -R 1000:1000 /dockerdata/myjenkins/jenkins_home

docker run --name myjenkins -e TZ="Asia/Shanghai" -p 8080:8080 -p 50000:50000 -v /dockerdata/myjenkins/jenkins_home:/var/jenkins_home jenkins

更新jenkins版本
docker cp /dockerdata/jenkins/war/jenkins.war 4cd13f52d1db:/usr/share/jenkins/

# 3.nginx 
docker run --name mynginx -v /home/dockerdata/mynginx/config/nginx.conf/nginx.conf:/etc/nginx/nginx.conf -p 8082:8082 -p 8083:8083 -d nginx

# 4.redis 
docker run -itd --name myredis -p 6379:6379 -v /dockerdata/myredis/data:/data redis:4.0 redis-server --appendonly yes --requirepass '123456'

密码：123456
