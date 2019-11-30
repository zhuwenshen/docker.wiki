# 1. build
docker build -t tomcat:7 . 

# 2.中文乱码问题 
设置编码
ENV LANG en_US.UTF-8

# 3.删除已停止容器
    sudo docker rm `docker ps -a|grep Exited|awk '{print $1}'`
    sudo docker container prune