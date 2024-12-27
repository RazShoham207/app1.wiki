Connect to your cluster using command line tooling to interact directly with cluster using kubectl, the command line tool for Kubernetes. Kubectl is available within the Azure Cloud Shell by default and can also be installed locally.

## Prerequisites
**1** [Install Azure CLI](https://go.microsoft.com/fwlink/?linkid=872496)

**2** [Install kubectl](https://go.microsoft.com/fwlink/?linkid=2233742)


## Set cluster context
**1** Open terminal

**2** Run the following commands:

### Login to your azure account

`az login` - Select relevant account and click **Continue**

Select the account you want to log in with. For more information on login with Azure CLI, see https://go.microsoft.com/fwlink/?linkid=2271136

Select a subscription and tenant (Type a number or Enter for no changes)


### Set the cluster subscription

`az account set --subscription 80fab2d0-ef24-4ff6-a7ed-02a816eee488`

### Download cluster credentials

`az aks get-credentials --resource-group restaurants-rg --name restaurants-aks --overwrite-existing`

### Sample commands

Once you have run the command above to connect to the cluster, you can run any **kubectl** commands. Here are a few examples of useful commands you can try.

List all deployments in all namespaces

`kubectl get deployments --all-namespaces=true`

List all deployments in a specific namespace

`kubectl get deployments --namespace <namespace-name>`

List details about a specific deployment

`kubectl describe deployment <deployment-name> --namespace <namespace-name>`

Get logs for all pods with a specific label

`kubectl logs -l <label-key>=<label-value>`

## Useful links

*   [Overview of kubectl](https://go.microsoft.com/fwlink/?linkid=2135816)

*   [Getting started with kubectl](https://go.microsoft.com/fwlink/?linkid=2135746)

*   [Kubectl cheat sheet](https://go.microsoft.com/fwlink/?linkid=2135748)

*   [Kubectl reference](https://go.microsoft.com/fwlink/?linkid=2135818)