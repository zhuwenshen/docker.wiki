### 安装
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh

### 自启动
    systemctl enable docker

### 配置加速和修改默认位置
    sudo mkdir -p /etc/docker
    sudo tee /etc/docker/daemon.json <<-'EOF'
    {
      "registry-mirrors": ["https://bo8cdohs.mirror.aliyuncs.com"],
      "max-concurrent-downloads": 10,
      "data-root": "/home/docker",
    }
    EOF
    sudo systemctl daemon-reload
    sudo systemctl restart docker

    #检查
    docker info
