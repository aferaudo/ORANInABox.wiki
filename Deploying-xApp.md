# Deploying custom xApp

## Required steps to install dms_cli tool
xApp onboarder provides a cli tool called dms_cli to facilitate xApp onboarding service to operators. It consumes the xApp descriptor and optionally additional schema file and produces xApp helm charts.
```bash
git clone https://github.com/o-ran-sc/ric-plt-appmgr.git

cd ric-plt-appmgr

# Switch to the branch corresponding to the Near-RT RIC
git checkout j-release

# go inside xapp onboarder
cd xapp_orchestrater/dev/xapp_onboarder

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

> :warning: WARNING: if you get this error: ```bash error: invalid command 'bdist_wheel'``` just run ```pip install wheel```

> ⚠️ WARNING: if you get an error with ```fire``` package just run ```pip install --upgrade pip setuptools wheel importlib_metadata```

> :heavy_exclamation_mark: Note: Be sure to use the virtual environment `.venv` just created (`. .venv/bin/activate`) to call the `dms_cli` command

> ⚠️ WARNING: if you get this error `ModuleNotFoundError: No module named 'pkg_resources'` run `pip install "setuptools<70"`

## Deploy a custom xApp
For this tutorial, we are going to use a kpm xApp that uses the Python xApp framework provided by OSC.

> :heavy_exclamation_mark: Note: This xApp is part of a broader, more complex project, so its structure may seem complex. Please focus on the core functionality rather than the code organization.

Instead of using `dms_cli` we download directly the `.tgz` file from this repository
> :warning: Warning: the version of the xApp included in this tutorial is too old!! Please refer to the [xDevSM xApp repository](https://github.com/wineslab/xDevSM-xapps-examples/tree/dev)
```bash
cd ric-plt-appmgr/xapp_orchestrater/dev/xapp_onboarder
wget https://github.com/aferaudo/ORANInABox/blob/main/xApp/kpm-xapp-0.1.0.tgz
```

Deploying the xApp using helm
```bash
helm install kpm-xapp kpm-xapp-0.1.0.tgz -n ricxapp
```

This xApp does not start automatically, so to start it we need to go inside the pod and run the `kpm_xapp.py ` script

```bash
kubectl exec -it -n ricxapp $(kubectl get pods -n ricxapp | grep ricxapp-kpm-xapp | awk '{print $1}') -- bash
python3 kpm_xapp.py
```

## Deploy the xapp with dms_cli
> :warning: WARNING: This won't be shown during the tutorial! You can use it to build your custom xApp
### Onboarding
To begin, ensure you have an instance of `ChartMuseum` running. You can do this either locally or through a Docker container.

You can run it by using a docker container
```bash
docker run --rm -u 0 -it -d -p 8090:8080 \
  -e DEBUG=1 -e STORAGE=local -e STORAGE_LOCAL_ROOTDIR=/charts \
  -v $(pwd)/charts:/charts chartmuseum/chartmuseum:latest

export CHART_REPO_URL=http://0.0.0.0:8090
```

Once ChartMuseum is running, you can onboard the xApp
```bash
dms_cli onboard \
  --config-file-path <your_custom_xapp>/config/config.json \
  --shcema_file_path  <your_custom_xapp>/config/schema.json
```
### Downloading the Helm Chart Package
To download the Helm chart for your xApp, use:
```bash
dms_cli download_helm_chart <your_xapp_name> <version>
```

### Deploy your xApp using helm
> :heavy_exclamation_mark: Note: You can also do this using `dms_cli install`. Please refer to [this tutorial](https://lf-o-ran-sc.atlassian.net/wiki/download/attachments/14123019/command_list.txt?version=1&modificationDate=1719164970168&cacheVersion=1&api=v2).

```bash
helm install <your_xapp_name> <your_xapp_name>-<version>.tgz -n ricxapp
```
