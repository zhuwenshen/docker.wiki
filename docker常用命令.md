# 1. build
docker build -t tomcat:7 . 

# 2.中文乱码问题 
设置编码
ENV LANG en_US.UTF-8