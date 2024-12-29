This GitHub repository includes the following modules:
1. [Terraform-aks-acr-restaurants](https://github.com/RazShoham207/app1/tree/http_connection/Terraform-aks-acr-restaurants)
- This module includes the Terraform files and [run-terraform.sh](https://github.com/RazShoham207/app1/blob/http_connection/Terraform-aks-acr-restaurants/run-terraform.sh) script that mange the installation of all the required Azure resources.
The installation process creates:
* DevOps-rg resource group with the following resources:

TBD - picture of the Azure portal
* Restaurants-rg resource group with the following resources:

TBD - picture of the Azure portal

1. [workflows](https://github.com/RazShoham207/app1/tree/http_connection/.github/workflows)
- This module includes the [deploy.yml](https://github.com/RazShoham207/app1/blob/http_connection/.github/workflows/deploy.yml) pipeline that mange the following:
> The Continue Integration process which end by storing the image and Helm Charts in the ACR (Azure Container Registry)
> The Continuous Delivery/Deployment process which end by deploying the image using the Helm Chart on AKS. The Deployment includes the following AKS elements:
TBD - to add all the elements the deploy create.

