# Deploying custom xApp

## Required steps to install dms_cli tool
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

To check that dms_cli works, run
```bash
dms_cli
```
> :heavy_exclamation_mark: Note: Be sure to use the virtual environment `.venv` just created (`. .venv/bin/activate`)