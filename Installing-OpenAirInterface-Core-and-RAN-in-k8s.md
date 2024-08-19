# Installing Core

Create core namespace
```bash
kubectl create ns oai-core
```

Clone repository with helm charts:
```bash
# Chart definitions (k8s deployments)
git clone https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed 
```

Change branch
```bash
# This is useful for chart versioning
git checkout tags/2024.w31 
```
> :heavy_exclamation_mark: Note: Core side the version used of each nfv is v2.0.1. However, this is useful for RAN side pods (UEs and gNB)

It will be good to configure an image pull secret to pull images from docker-hub because of the anonymous pull limit of 100 in docker-hub. This may cause that some pods remain in ```NOT READY``` state.

![Screenshot 2024-08-14 153243](https://github.com/user-attachments/assets/59b593e8-3c04-4984-b316-8986ad8b45d9)

To configure docker-hub image pull secret:
```bash
kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v1/ --docker-username=<your-name> --docker-password=<your-pword> --docker-email=<your-email>`
```

Fetch missing dependencies
```bash
cd oai-cn5g-fed/charts/oai-5g-core/oai-5g-basic/
helm dependency update
```
Install charts
```bash
helm install basic oai-5g-basic/ -n oai-core
```

Check the logs `smf` and `upf` to see that the PFCP session is properly configured
```bash
kubectl logs -l app.kubernetes.io/name=oai-smf -n oai-core | grep 'handle_receive(16 bytes)' | wc -l
kubectl logs -l app.kubernetes.io/name=oai-upf -n oai-core | grep 'handle_receive(16 bytes)' | wc -l
```
If the value is more than 1 for both then it will verify that `smf` and `upf` have successfully registered to `nrf` and there is a PFCP session.
> :heavy_exclamation_mark: Note: This tutorial is extracted from [this](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/2024.w31/docs/DEPLOY_SA5G_HC.md?ref_type=tags) oai tutorial.


# Installing RAN

Create core namespace
```bash
kubectl create ns oai-ran
```

We will use the charts provided by the previous repo, but we need to make some changes.