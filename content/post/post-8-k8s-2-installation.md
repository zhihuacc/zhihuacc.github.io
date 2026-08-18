---
title:       "Setup a Multi-Node Kubernetes Cluster from Scratch"
subtitle:    ""
description: ""
date:        2026-08-18
author:      ""
image:       ""
tags:        ["kubernetes", "cloud computing"]
categories:  ["Tech" ]
---
Setup a Multi-Node Kubernetes Cluster from Scratch

# Prepare Nodes
The steps in this section must be done in every node.
## Basic Setting
Load two necessary kernel modules, `overlay` and `br_netfilter`. `overlay` module drives overlay fs that's required by container runtime, e.g., `containerd`. `br_netfilter` forces bridge traffic up to layer 3 so that iptables/nftables, NAT and other L3 operations can be applied on.

```shell
# load the two modules
sudo modprobe overlay
sudo modprobe br_netfilter

# make it persistent by loading them every time the system starts
sudo cat << EOF | sudo tee /etc/modules-load.d/modules.conf
overlay
br_netfilter
EOF

sudo cat << EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

Disable swap
```shell
sudo swapoff -a

# make it persistent
sudo sed -i '/ swap /s/^/#/' /etc/fstab

# check if swap space becomes 0
free -h
```

## Install `containerd`

Install `containered` and set its config file properly. `SystemdCgroup=true` makes `containerd` use the system's cgroup manager which will be used by `kubelet` as well.
```shell
sudo apt install -y containerd

sudo mkdir -v /etc/containerd

sudo containerd config default | sudo tee /etc/containerd/config.toml

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

cat /etc/containerd/config.toml | grep Systemd

sudo systemctl restart containerd
sudo systemctl enable containerd
```

## Install Kubernetes Components

Prepare apt to access k8s repository
```shell
sudo apt install -y apt-transport-https ca-certificates curl gpg

# Add k8s of v1.29 repository to apt to install k8s components
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list

# May get error as "The repository 'https://pkgs.k8s.io/core:/stable:/v1.29/deb  InRelease' is not signed" if something goes wrong
sudo apt update
```

`kubeadm` is the tool to setup k8s nodes. `kubelet` is the system service that manages pods in this node. It is not a pod or deployment itself. `kubectl` is a cli to communicate with the cluster apiserver and administor the cluster.
```shell
sudo apt install -y kubelet kubeadm kubectl

# 'mark hold' will prevent accidental upgrades which is helpful in practice to maintain a stable cluster.
sudo apt-mark hold kubelet kubeadm kubectl
```

# Setup a Controlplane Node

## Init a Controlplane Node
`--pod-network-cidr=10.244.0.0/16` specifies an IP cidr that will be assigned to pods. Note that the `pod-network-cidr` must be compatible with CNI's setting.
```shell
sudo kubeadm init --pod-network-cidr=10.244.0.0/16  --apiserver-advertise-address=$CTRLPLANE_NODE_IP

# The below 3 commands are from the output of the above command. They allow nonroot user to use kubectl commands without sudo
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Check the node's status
kubectl get nodes -o wide
```
The controlplane node should not be `ready` bcas no CNI is installed yet.

The `kubeadm init` will produce a full command `kubeadm join` at the end of the its output. Keep it for later use.

## Install CNI Calico

Calico has a field `CALICO_IPV4POOL_CIDR` in the manifest file that is default to `192.168.0.0/16`. This cidr must be same as kubeadm's `pod-network-cidr`. Luckily recent calico will detect the current running cluster's setting and use that one. Otherwise, need edit calico's manifest file to use the same cidr.

```shell
curl https://raw.githubusercontent.com/projectcalico/calico/v3.28.5/manifests/calico.yaml -O

kubectl apply -f calico.yaml

# Check if every system pod and every node is ready
kubectl get pods -n kube-system
kubectl get nodes

# Check if spec.cidr is same as the specified pod-network-cidr
kubectl get ippools.crd.projectcalico.org default-ipv4-ippool -o yaml
```

## Use Alternative CNI Cilium
[TODO]

# Add a Worker Node

Run the `kubeadm join` that is given by `kubeadm init` on a prepared worker node.
```shell
 kubeadm join $CTRLPLANE_NODE_IP:6443 --token u71dd1.xxxxx \
        --discovery-token-ca-cert-hash sha256:xxxxx
```

Go to master node to check with `kube get nodes`. Need do the below to use `kubectl` in worker node.
```shell
mkdir -p $HOME/.kube
scp $USER@$CTRLPLANE_NODE_IP:~/.kube/config $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

# Add More Controlplane Nodes for High Availability
[TODO]