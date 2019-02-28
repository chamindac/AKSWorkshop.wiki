# AKS HTTP Routing

_Note: usage of subscription id not required if only having one subscription_

## Creating cluster and enable http routing
* Login

`az login`
* Create Cluster - can skip if existing cluster used

`az group create -n 'resourcegroupname' -l 'location' --subscription "subscription id or name"` - Creating resource group

`az aks create -n 'clustername' -g 'resourcegroupname' -l 'location' --disable-rbac --subscription "subscription id or name"` - create AKS cluster

* Connecting to AKS cluster (_kubectl should have been setup by now. If not refer [connect to cluster](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough#connect-to-the-cluster)_)

`az aks get-credentials n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name"`

`kubectl get nodes`

* Check for http application routing resources with below command

`kubectl get deployments --namespace kube-system`

`kubectl get services --namespace kube-system`

`kubectl get configmaps --namespace kube-system`

`kubectl get secrets --namespace kube-system`


* Enable http routing in AKS cluster

`az aks enable-addons -a http_application_routing -n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name"`
* Connecting to AKS cluster (_kubectl should have been setup by now. If not refer [connect to cluster](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough#connect-to-the-cluster)_)

`az aks get-credentials n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name"`

`kubectl get nodes`

* Check http application routing resources with below command

`kubectl get deployments --namespace kube-system`

`kubectl get services --namespace kube-system`

`kubectl get configmaps --namespace kube-system`

`kubectl get secrets --namespace kube-system`

* Log for troubleshoot

`kubectl logs -f deploy/addon-http-application-routing-external-dns -n kube-system`

`kubectl logs -f deploy/addon-http-application-routing-nginx-ingress-controller -n kube-system`

## Deploying party clippy app from [https://r.j3ss.co/](https://r.j3ss.co/) docker image
* Download [yaml file here](https://github.com/chamindac/AKSWorkshop/blob/master/httpRouting/partyclippy.yml) to c:\temp folder in your hard drive.
* Copy dnszone name from auto created resource group in Azure portal for AKS cluster

![dns zone](https://github.com/chamindac/AKSWorkshop/blob/master/httpRouting/dnszone.png)

* Replace `<CLUSTER_SPECIFIC_DNS_ZONE>` with the dns zone name in the downloaded yaml file.
* Apply yaml file to deploy party clippy to AKS (from the downloaded directory)

`kubectl apply -f partyclippy.yml`

* Open a browser and use http://party-clippy.dnszonename  to view the app (_It may take couple of minutes to get the app ready in cluster_)
![party clippy](https://github.com/chamindac/AKSWorkshop/blob/master/httpRouting/partyclippy.png)

## Removing http routing
* Remove http routing from cluster

` az aks disable-addons -a http_application_routing -n 'clustername' -g 'resourcegroupname' --subscription "subscription id or name" --no-wait`

Check the party clippy url in the browser and it is not working any more.

* Check http application routing resources 

`kubectl get deployments --namespace kube-system`

`kubectl get services --namespace kube-system`

`kubectl get configmaps --namespace kube-system`

`kubectl get secrets --namespace kube-system`

* Delete http routing addon resources to clean up cluster. Repeat for all http routing resources

`kubectl delete configmaps addon-http-application-routing-nginx-configuration --namespace kube-system`

* Removing party clippy

`kubectl delete -f partyclippy.yml`
