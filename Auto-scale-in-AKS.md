## Prepare for auto scale

* Add AKS Preview extension required to setup a cluster that uses scale sets

```az extension add --name aks-preview --subscription "subscription id or name"```

* Register for VMSSPreview feature flag should be enabled to use AKS with scale sets

```az feature register --name VMSSPreview --namespace Microsoft.ContainerService --subscription "subscription id or name"```

* Check if feature registered

```az feature list -o table --query "[?contains(name, 'Microsoft.ContainerService/VMSSPreview')].{Name:name,State:properties.state}" --subscription "subscription id or name"```

```az provider register --namespace Microsoft.ContainerService --subscription "subscription id or name"```

## Create AKS Cluster
```az group create -n 'aksautoscalerg' -l 'eastus' --subscription "subscription id or name"```

```
az aks create --resource-group aksautoscalerg --name AKSAutoScale01 --kubernetes-version 1.12.4 --node-count 1 --enable-vmss --enable-cluster-autoscaler --min-count 1 --max-count 3 --subscription "subscription id or name"
```