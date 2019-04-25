## Create a resource group
```
az group create --name open-ocr-kubernetes-rg --location eastus
```
## Create a cluster

```
az aks create \
    --resource-group open-ocr-kubernetes-rg \
    --name open-ocr-kubernetes \
    --node-count 3 \
    --enable-addons monitoring \
    --generate-ssh-keys
```
## Install kubectl

```
az aks install-cli
```
### Get the cluster credentials
```
az aks get-credentials --resource-group open-ocr-kubernetes-rg --name open-ocr-kubernetes
```

## Launch Kubernetes Services

See the [Generic Kubernetes Instructions](https://github.com/tleyden/open-ocr/tree/master/kubernetes) for the remaining steps.

# References

* https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough



