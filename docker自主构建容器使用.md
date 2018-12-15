# 1. tomcat7
docker run -t --name mytomcat7 -p 8080:8080 -v /dockerdata/mytomcat7/logs:/tomcat/logs -v /dockerdata/mytomcat7/webapps:/tomcat/webapps  registry.cn-hangzhou.aliyuncs.com/zhuwenshen/tomcat:7
