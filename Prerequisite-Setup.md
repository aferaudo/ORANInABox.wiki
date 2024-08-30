# VM Setup
Ubuntu 22.04, 4 CPUs (type `host`) and >= 16GB of RAM
```bash
Linux oraninabox 6.8.0-40-generic #40~22.04.3-Ubuntu
```

> :heavy_exclamation_mark: Note: These hardware requirements rely on the [oai core](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/master/docs/DEPLOY_SA5G_HC.md) and ran requirements. You can also create a VM with less RAM (16GB) or deploy this on two vms using [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)


# Installing docker
```bash
sudo apt update
```
Setup Docker's ```apt``` repository:
```bash
sudo apt-get update
sudo apt-get install ca-certificates curl 
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

Install docker:
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Add your user to the ```docker``` group: 
```bash
sudo usermod -aG docker $USER && newgrp docker
```

# Installing kubectl and minikube

Create a directory:
```bash
mkdir installers
cd installers
```

### Install kubectl
Download the latest release of kubectl:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

You can also download a specific version. Please refer to the [official tutorial](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/).

Download kubectl checksum to validate the binary:
```bash

# Download the checksum
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"

# Validate the binary
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# The output should be: kubectl: OK
# If the output is kubectl: FAILED refer to the official guide

# Install the kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

```

### Install and start minikube
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64
```

Start minikube:
```bash
minikube start --memory 16384 --cpus 4  --driver docker --cni calico
```

Ouput:
![image](https://github.com/user-attachments/assets/c8c520d4-5a2d-482b-8c43-75b52baf1965)

# Installing helm

Download helm binary

```bash
# The version we download is the one indicated by ORAN SC in their RIC installation guides
wget https://get.helm.sh/helm-v3.11.2-linux-amd64.tar.gz 
tar xvzpf helm-v3.11.2-linux-amd64.tar.gz
```

Install helm
```bash
sudo cp linux-amd64/helm /usr/local/bin/
```

Try that it works fine
```bash
helm version
```

# Other tools needed
```bash
sudo apt update
sudo apt install tmux gcc-12 build-essential cmake autotools-dev automake libsctp-dev cmake-curses-gui libpcre2-dev jq -y
```


