# Setting UP CI/CD for AKS - Manually

## Get the Dev Env ready
* Setup [docker for windows](https://docs.docker.com/docker-for-windows/install/) community edition with Linux containers.
* Install git for windows [Download git for windows](https://git-scm.com/download/win)
* Install [https://code.visualstudio.com/download](vscode)
* Install .NET Core  SDK ([Download installer and install](https://dotnet.microsoft.com/download/dotnet-core/2.2))
* Add [git ignore generator extension to vscode](https://marketplace.visualstudio.com/items?itemName=piotrpalarz.vscode-gitignore-generator)
* Add [C# extension to vscode](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)
* Add [docker extension to vscode](https://marketplace.visualstudio.com/items?itemName=PeterJausovec.vscode-docker)

## Create ASP.NET Core project
* Create a Team Project in Azure DevOps with a Git repo
* In vscode Command Platte execute command git clone and provide the clone url of the Azure DevOps Git repo
* Once prompted Open Repository in vscode
* In a Terminal window in vs code execute below command to create new ASP.NET Core project. 

`dotnet new webapp` 
* To test the newly created web app execute below commands.

`dotnet build`

`dotnet run`
![dotnet run](https://github.com/chamindac/AKSWorkshop/blob/master/Manual%20CICD%20for%20AKS/dotnetrun.png)
* 