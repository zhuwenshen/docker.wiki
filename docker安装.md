### 安装
    curl -fsSL https://get.docker.com -o get-docker.sh
    sh get-docker.sh
### centos8.0安装
    curl https://download.docker.com/linux/centos/docker-ce.repo -o /etc/yum.repos.d/docker-ce.repo
    dnf install -y https://download.docker.com/linux/fedora/30/x86_64/stable/Packages/containerd.io-1.2.6-3.3.fc30.x86_64.rpm
    dnf install -y docker-ce

### 自启动
    systemctl enable docker

### 配置加速和修改默认位置
    sudo mkdir -p /etc/docker
    sudo tee /etc/docker/daemon.json <<-'EOF'
    {
      "registry-mirrors": ["https://bo8cdohs.mirror.aliyuncs.com"],
      "log-driver": "json-file",
      "log-opts": {
	 "max-size": "100m"
      },
      "max-concurrent-downloads": 10,
      "data-root": "/home/docker"
    }
    EOF
    sudo systemctl daemon-reload
    sudo systemctl restart docker

    # 增加私服
    "insecure-registries": [
       "192.168.199.100:5000"
    ]

    #检查
    docker info

    #允许远程连接
    #增加
    "hosts":["tcp://0.0.0.0:2375","unix:///var/run/docker.sock"]

    #然后执行
    sed -i 's/dockerd\ \-H\ fd\:\/\//dockerd/g' /lib/systemd/system/docker.service

### k8s配置
   
   	cat > /etc/docker/daemon.json <<EOF
	{
	  "exec-opts": ["native.cgroupdriver=systemd"],
	  "log-driver": "json-file",
	  "log-opts": {
		"max-size": "100m"
	  },
	  "storage-driver": "overlay2",
	  "storage-opts": [
		"overlay2.override_kernel_check=true"
	  ],
	  "registry-mirrors": ["https://bo8cdohs.mirror.aliyuncs.com"],
	  "max-concurrent-downloads": 10,
	  "data-root": "/home/docker"
	}
	EOF

### docker-compose安装
    curl -L https://github.com/docker/compose/releases/download/1.25.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
    chmod +x /usr/local/bin/docker-compose



