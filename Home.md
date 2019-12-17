# 0.修改时区
1. -e TZ="Asia/Shanghai"
2.docker cp /etc/localtime [容器ID或者NAME]:/etc/localtime
3.-v /etc/localtime:/etc/localtime:ro


4. --privileged=true 获取root权限

 
# 1. 安装mysql
docker run -d -e MYSQL_ROOT_PASSWORD=密码 --name mysql8 --restart always -v /dockerdata/mysql8/data8.0:/var/lib/mysql -p 3306:3306 mysql:8.0 --character-set-server=utf8 --collation-server=utf8_general_ci

进入容器中

docker exec -it mysql8 mysql -uroot -p密码

ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '密码';

# 2. myspringboot
docker run -t --name testdate --restart always -p 80:8080 -v /dockerdata/testdate/jar:/jar registry.cn-hangzhou.aliyuncs.com/zhuwenshen/myspringboot:1.1
# 3. oracle
docker run -d --name myoracle -e WEB_CONSOLE=false -e PASS=123456789 -p 1521:1521 -v /home/dockerdata/myoracle/data:/u01/app/oracle sath89/oracle-ee-11g

查看安装日志
docker logs -f myoracle 

# 4.maven私服
```
docker run --rm -d --privileged=true -e TZ="Asia/Shanghai" \
 -p 7999:8081 --name mynexus \
-v /dockerdata/mynexus/nexus-data:/var/nexus-data sonatype/nexus3
```
访问地址 http://ip:7999/  初始账号密码为admin/admin123

# 5.shadowsocks
    docker run -e PASSWORD=<password> -p<server-port>:8388 -p<server-port>:8388/udp -d shadowsocks/shadowsocks-libev

# 6.xtaci/kcptun
    docker run --name kcptun -p 29900:29900/udp -d --restart=always xtaci/kcptun server -t "服务器ip:服务器端口" -l ":29900" -key kcptun的密码 -crypt aes -datashard 10 -parityshard 3 -mtu 1350 -sndwnd 512 -rcvwnd 512 -dscp 0 -mode fast2 --nocomp false