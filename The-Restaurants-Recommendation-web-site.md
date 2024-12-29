This GitHub repository includes the following modules:
1. [Terraform-aks-acr-restaurants](https://github.com/RazShoham207/app1/tree/http_connection/Terraform-aks-acr-restaurants)
- This module includes the Terraform files and [run-terraform.sh](https://github.com/RazShoham207/app1/blob/http_connection/Terraform-aks-acr-restaurants/run-terraform.sh) script that mange the installation of all the required Azure resources.
The installation process creates:
* DevOps-rg resource group with the following resources:

TBD - picture of the Azure portal
* Restaurants-rg resource group with the following resources:

TBD - picture of the Azure portal

2. [workflows](https://github.com/RazShoham207/app1/tree/http_connection/.github/workflows)
- This module includes the [deploy.yml](https://github.com/RazShoham207/app1/blob/http_connection/.github/workflows/deploy.yml) pipeline that mange the following:
> The Continue Integration process which end by storing the image and Helm Charts in the ACR (Azure Container Registry)
> The Continuous Delivery/Deployment process which end by deploying the image using the Helm Chart on AKS. The Deployment includes the following AKS elements:
TBD - to add all the elements the deploy create.

3. [restaurants-charts](https://github.com/RazShoham207/app1/tree/http_connection/restaurants-charts)
- This module includes the Helm Chart files and templates

4. The last module is the Python web application that includes the files:
* app.py
* Dockerfile
* templates/index.html
* static/css/styles.css
* static/my_place.jpg
* favicon.ico

TBD - to add explanations


