### 安装
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh

### 自启动
    systemctl enable docker

### 配置加速
    sudo mkdir -p /etc/docker
    sudo tee /etc/docker/daemon.json <<-'EOF'
    {
      "registry-mirrors": ["https://bo8cdohs.mirror.aliyuncs.com"]
    }
    EOF
    sudo systemctl daemon-reload
    sudo systemctl restart docker

## 修改默认存储位置
    mkdir -p /home/docker

    #复制容器内容(复制后的部分容器不可用)
    #cp -rvf /var/lib/docker/* /home/docker

    systemctl stop docker

    vim /etc/systemd/system/multi-user.target.wants/docker.service
    #在ExecStart中增加 --graph=/home/docker
    #ExecStart=/usr/bin/dockerd --graph=/home/docker
    sed -i 's/ExecStart=\/usr\/bin\/dockerd/ExecStart=\/usr\/bin\/dockerd --graph=\/home\/docker/g' /etc/systemd/system/multi-user.target.wants/docker.service

    systemctl daemon-reload
    systemctl start docker

    #检查
    docker info
