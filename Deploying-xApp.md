# Deploying custom xApp

## Required steps to install dms_cli tool
xApp onboarder provides a cli tool called dms_cli to facilitate xApp onboarding service to operators. It consumes the xApp descriptor and optionally additional schema file and produces xApp helm charts.
```bash
git clone https://github.com/o-ran-sc/ric-plt-appmgr.git

# Switch to the branch corresponding to the Near-RT RIC
git checkout j-release

# go inside xapp onboarder
cd ric-plt-appmgr/xapp_orchestrater/dev/xapp_onboarder

# installing python 3.9 (needed for this repo)
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update

# installing python and python venv
sudo apt install python3.9-dev python3.9-venv

# create virtual environment
python3.9 -m venv .venv

# activate the virtual environment
. .venv/bin/activate

# install requirements
pip install -r requirements.txt
pip install .
```

> :warning: WARNING: if you get this error: ```bash error: invalid command 'bdist_wheel'``` just run ```pip install wheel``

> :heavy_exclamation_mark: Note: Be sure to use the virtual environment `.venv` just created (`. .venv/bin/activate`) to call the `dms_cli` command

## Deploy a custom xApp
For this tutorial, we are going to use a kpm xApp that uses the Python xApp framework provided by OSC.

> :heavy_exclamation_mark: Note: This xApp is part of a broader, more complex project, so its structure may seem complex. Please focus on the core functionality rather than the code organization.

Instead of using `dms_cli` we download directly the `.tgz` file from this repository
```bash
cd ric-plt-appmgr/xapp_orchestrater/dev/xapp_onboarder
wget https://github.com/aferaudo/ORANInABox/blob/main/xApp/kpm-xapp-0.1.0.tgz
```

## Deploy the xapp with dms_cli
> :warning: WARNING: This is not shown during the tutorial! You can use it to build your custom xApp




## Deploy the xapp (no dms_cli)
```bash
helm install kpm-xapp kpm-xapp-0.1.0.tgz -n ricxapp
```

The xApp does not start automatically, so to start it we need to go inside the pod and run the `kpm_xapp.py ` script

```bash
kubectl exec -it -n ricxapp $(kubectl get pods -n ricxapp | grep ricxapp-kpm-xapp | awk '{print $1}') -- bash
python3 kpm_xapp.py
```