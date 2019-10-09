1. add file /etc/docker/daemon.json
```
{
  "registry-mirrors": ["https://registry.docker-cn.com"]
}
```

2. update /lib/systemd/system/docker.service
```
ExecStart=/usr/bin/dockerd --registry-mirror=https://registry.docker-cn.com
```

3. restart docker service
```
sudo systemctl restart docker
sudo service docker restart
```