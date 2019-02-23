# AKS HTTP Routing

_Note: usage of subscription id not required if only having one subscription_

## Creating cluster and enable http routing
* Login

`az login`
* Create Cluster - can skip if existing cluster used

`az group create -n 'resourcegroupname' -l 'location' --subscription "subscription id or name"` - Creating resource group

`az aks create -n 'clustername' -g 'resourcegroupname' -l 'location' --subscription "subscription id or name"` - create AKS cluster
* Enable http routing in AKS cluster

`az aks enable-addons -a http_application_routing -n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name"`
* Connecting to AKS cluster (_kubectl should have been setup by now. If not refer [connect to cluster](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough#connect-to-the-cluster)_)

`az aks get-credentials n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name"`

`kubectl get nodes`


