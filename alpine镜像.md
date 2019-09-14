### 1. 安装bash
    docker exec -it py3 apk add bash

### 2. 设置时区
    1. -e TZ='Asia/Shanghai' (无效)
    2. RUN apk --no-cache add tzdata  
    3. docker exec py3 apk add tzdata 

