# Prerequisite
Be sure to follow the guide provided [here](https://github.com/aferaudo/ORANInABox/wiki/Prerequisite-Setup)


# Deploying nearRT RIC OSC release J in minikube
> Note: This guide is valid for any k8s deployment

Clone the repository
```bash
git clone https://github.com/o-ran-sc/ric-plt-ric-dep.git
cd ric-plt-ric-dep
git checkout j-release
```

Install chartmuseum and common charts
```bash
# be sure to be in the bin folder
cd bin
# This script will create a docker container running chartmuseum and will create a repo with common charts used to build the ric
sudo ./install_common_templates_to_helm.sh 
```

Map docker images with those used by minikube
```bash
eval $(minikube -p minikube docker-env)
```
> :heavy_exclamation_mark: Note: to revert this you can use: `eval $(minikube docker-env -u)`

Create a file called versions.txt containing near-RT RIC images 
```bash
# versions.txt file
nexus3.o-ran-sc.org:10004/o-ran-sc/ric-plt-a1:3.2.2
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-appmgr:0.5.8
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-dbaas:0.6.4
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-e2mgr:6.0.5
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-e2:6.0.6
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-rtmgr:0.9.6
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-submgr:0.10.2
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-vespamgr:0.7.5
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-o1:0.6.3
nexus3.o-ran-sc.org:10002/o-ran-sc/ric-plt-alarmmanager:0.5.16
nexus3.o-ran-sc.org:10002/o-ran-sc/it-dep-init:0.0.1
docker.io/prom/prometheus:v2.18.1
docker.io/kong/kubernetes-ingress-controller:0.7.0
docker.io/kong:3.6
docker.io/prom/alertmanager:v0.20.0
```

Now, download all the images to speed up the process building (optional)
```bash
for i in `cat versions.txt`; do echo $i; docker pull $i; done
```

> :heavy_exclamation_mark: If you pulled the images before running `eval $(minikube -p minikube docker-env)`, you must load each image into Minikube manually. To do this, use the following command for each image `minikube image load my-image:latest`



Deploy the near-RT RIC using the `install` script
```bash
./install -f ../RECIPE_EXAMPLE/example_recipe_oran_j_release.yaml
```

By running `kubectl get pods -n ricplt` you should have the following output
![image](https://github.com/user-attachments/assets/77944bf4-86c0-4124-98a1-ce26d6110c6b)


# Removing nearRT RIC from deployment
```bash
cd bin
./uninstall
```






