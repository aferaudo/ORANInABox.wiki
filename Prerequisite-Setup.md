# VM Setup
Ubuntu 22.04, 4 CPUs and 32GB of RAM
```bash
Linux oraninabox 6.8.0-40-generic #40~22.04.3-Ubuntu
```

# Installing kubectl and minikube

Create a directory:
```bash
mkdir installers
cd installers
```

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

