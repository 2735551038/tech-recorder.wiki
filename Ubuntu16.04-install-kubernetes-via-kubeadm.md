/etc/hostname  k8s-master
/etc/hosts  127.0.0.1  k8s-master

192.168.3.134 k8s-master


/etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1


sudo apt-get update
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
# step 2: 安装GPG证书
curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
# Step 3: 写入软件源信息
sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
# Step 4: 更新并安装 Docker-CE
sudo apt-get -y update
sudo apt-get -y install docker-ce


kubernetes 16.4   docker 18.09


 apt-cache madison docker-ce

 sudo apt-get install docker-ce=5:18.09.0~3-0~ubuntu-xenial docker-ce-cli=5:18.09.0~3-0~ubuntu-xenial containerd.io
 
 
 sudo vi /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}

sudo systemctl restart docker
sudo systemctl status docker

 
 curl -s https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | sudo apt-key add -

echo "deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main" >>/etc/apt/sources.list.d/kubernetes.list


1.16.4-00

sudo apt-get install -y kubelet=1.16.4-00 kubeadm=1.16.4-00 kubectl=1.16.4-00

sudo apt-mark hold docker-ce=5:18.09.0~3-0~ubuntu-xenial kubelet=1.16.4-00 kubeadm=1.16.4-00 kubectl=1.16.4-00

#同步时间
ntpdate time.windows.com
# pull the images prehand
sudo kubeadm config images pull

sudo kubeadm init --image-repository registry.aliyuncs.com/google_containers --kubernetes-version v1.16.4  --service-cidr=10.1.0.0/16 --pod-network-cidr=10.244.0.0/16



mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

https://kubernetes.io/docs/concepts/cluster-administration/addons

kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"


kubeadm join 192.168.3.134:6443 --token 9gxigp.xri07q866yyqfvwk \
    --discovery-token-ca-cert-hash sha256:6acd0e963ab1c1b9ca34a28b5abb5f12797f01b45446b44be719d110740d7cb5
	