### Installing K8s
```bash
sudo apt update && sudo apt upgrade -y
sudo hostnamectl set-hostname cp
# Swap is basically the space in disk which is used to move memory pages in there when the memory is utilised. This gives the illusion of more memory
# Essentially it prevents OOM errors since now more memory can be pulled in from disk since RAM is used
# Kubernetes pods MUST have OOM !! If swap is enabled, pod resources will not have gurarnteed! And pods will then steal resources from other pods 
sudo swapoff -a
# Make it permanent
sudo sed -i '/ swap / s/^/#/' /etc/fstab
# Or mask it
sudo systemctl mask swap.target
#overlay  - This module provides the OverlayFS union filesystem, which is what Docker and containerd use by default for container image layers. Its the same thing a docker layer. internal is read only, outer is writable on top of inner
# br netfilter - allows iptables rules to apply to traffic on Linux bridges (like docker0, cni0, flannel.1). Here's why it matters for Kubernetes. Without this, iptable dont apply to virtual interfaces and no load balancing and stuff

# Make persistent
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Enable them instantyl without reboot
sudo modprobe overlay
sudo modprobe br_netfilter

# TO enable iptables on the pod to pod traffic and also Ip forwarding
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system

# Install containerd on all nodes
sudo apt install gpg -y
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update -y
sudo apt install -y containerd.io
sudo systemctl enable containerd


# Create a dir and create basic config file and save it
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
# find line SystemdCgroup = true and make it to true so that we can have systemd for cgroup rather than cgroupfs
sudo vim /etc/containerd/config.toml

sudo systemctl restart containerd

# Install kubeadm
sudo apt install -y apt-transport-https ca-certificates curl gpg
# Get public signing key
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.36/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add 1.36 version repo
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.36/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
# Update repos
sudo apt update -y

# Try this to search for kubeadm version and arch info [exam style]
sudo apt list kubeadm -a

# Install kubeadm, kubelet, kubectl in all the nodes
sudo apt install kubeadm kubelet kubectl -y

# enable kubelet
sudo systemctl enable --now kubelet

# In cp node
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address=10.0.29.131
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# In DP nodes
sudo kubeadm join 10.0.29.131:6443 --token ulk50l.l2g8on20ejze805f --discovery-token-ca-cert-hash sha256:f379e788578812325df5c5cb142301834f91f5ce7c7233ebe3cda03860cd65f1


# Install crictl for debugging pods and whatever when kubectl doesnt fucking work
VERSION="v1.36.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz

# Disable warning in crictl

sudo tee /etc/crictl.yaml > /dev/null <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

# Install a CNI

kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/v1_crd_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/tigera-operator.yaml

curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/custom-resources-bpf.yaml

# Edit that and change encapsulation from VXLAN to None
vim custom-resources-bpf.yaml
kubectl create -f custom-resources-bpf.yaml

# Make sure to stop source destination checks in EC2 instances since the pod will communicate on different CIDR than the VPC CIDR range

# The reason the nodes are not ready is that kubelet is not working on that node or else calico/some CNI is not configured properly.
```