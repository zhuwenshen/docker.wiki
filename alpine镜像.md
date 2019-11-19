### 1. 进入命令模式
    docker exec -it alpine3 sh

### 2. 安装bash
    docker exec -it alpine3 apk add bash

### 3. 设置时区
    1. -e TZ='Asia/Shanghai' (无效)
    2. ENV  TZ='Asia/Shanghai'  
       RUN apk --no-cache add tzdata \
            && ln -sf /usr/share/zoneinfo/$TZ /etc/localtime \  
            && echo $TZ > /etc/timezone
    3. docker exec -it alpine3 sh  
       TZ='Asia/Shanghai'  
       apk --no-cache add tzdata  
       ln -sf /usr/share/zoneinfo/$TZ /etc/localtime  
       echo $TZ > /etc/timezone  

### 4. jupyter
    docker run --name jupyter -p 6006:6006 \  
      -v /home/docketdata/jupyter/data:/app/data -e PASSWD='123' \  
      registry.cn-hangzhou.aliyuncs.com/zhuwenshen/jupyter:1.0

### 5.更换阿里云镜像
    sed -i 's/dl-cdn.alpinelinux.org/mirrors.aliyun.com/g' /etc/apk/repositories
    
