* Go to Azure Portal (https://portal.azure.com)

* Search "DevOps" and select DevOps project from the list
<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/NewDevOpsproj.png" height="200" width="500">

* Click on Create DevOps project button

<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/CreateDevOpsproj.png" height="200" width="500">

* Select preferred development platform among suggestions.Select .NET for this demo.Click next and move to next step.

<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/Selectlanguage.png" height="200" width="500">

* Select the framework.Select ASP.NET Core for this demo.Click Next and move to next step.

<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/Framework.png" height="500" width="500">

* Select Azure service to deploy the application.Move to next step.
<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/selectAKs.png" height="500" width="400">

* So far we have selected technologies going to use with the application development process.Fill following details.
1. Project Name - Give suitable name
2. Azure DevOps Organization - Select the azure devops organization from the dropdown or can create new one from the Additional settings section
2. Subscription - Select the relevant subscription from the dropdown
3. Cluster name - Give the suitable name for the cluster
4. Location - Select region for the cluster
<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/AddProjname.png" height="500" width="400">

* Move to Additional settings

* Under additional settings give following details.
1. If you are going to create a new DevOps oragnization,select Yes and give organization details.otherwise select No.
2. Give the resource group
3. Select Application insight location - select region
4. Select Kubernetes version 
5. Select number of nodes in the cluster
6. Select Node size
7. Select Log Analytics location
8. Give name for the container registry
9. Select container registry SKU
10. Select container registry location

<img src="https://github.com/chamindac/AKSWorkshop/blob/master/Azure%20DevOps%20Project/AdditionalSettings.png" height="700" width="400">

* Click Ok and click Done

* After deployment completed goto DevOps organization and you would be able to find newly created DevOps project


