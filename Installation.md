# Installation:

## Prerequisites

Before you start the installation:
1. Verify you have the **Azure Subscription ID**
2. Clone the [RazShoham207/app1 repository from GitHub](https://github.com/RazShoham207/app1), by running: `git clone https://github.com/RazShoham207/app1.git`
3. Add **App registration** in the **Microsoft Entra ID**
* Login to the [Azure portal](https://portal.azure.com/#home)
* Select [Microsoft Entra ID](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview)
* Select **Add** --> **App registration**
![image](https://github.com/user-attachments/assets/93dc7292-74bb-48e2-882e-2b2fd2becef4)
* In the **Name** field write: **restaurants-sp**
* Select the proper **Supported account types** for you or keep the default and click on 
![image](https://github.com/user-attachments/assets/b2ad127b-f34f-4955-914d-8d3c60a13117)

> > **Note:** The secret value can be copied only at this stage. Copy and save it for future use.

4. Add a **Client secret** to the **restaurants-sp** application
* Select the  new **restaurants-sp** application and then click on 
![image](https://github.com/user-attachments/assets/cb4166d5-161b-4879-8f54-78980a9373d2)
in the left menu
* Click on 
![image](https://github.com/user-attachments/assets/5b06ba7b-1cc7-4260-a7b1-f25ded5311df)
* Add Description (for exampe: restaurants-sp-secret), choose Expires and click 
![image](https://github.com/user-attachments/assets/1d77613a-ae56-4689-97b3-ac0a3e0c7444)

5. Associate the **restaurants-sp** application with the Azure Subscriptions

* Run the following commands:

> > `az login`

> > `az role assignment create --assignee <**Application (client) ID**> --role Owner --scope /subscriptions/<**Subscription ID**>`

6. Update the following variables in the **restaurants-installation.sh** script file which was cloned from the repo:
* SUBSCRIPTION_ID="80fab2d0-ef24-4ff6-a7ed-02a816eee488"
* DEVOPS_RESOURCE_GROUP_NAME="DevOps-rg"
* STORAGE_ACCOUNT_NAME="restaurantstfstatesa"
* CONTAINER_NAME="tfstate"
* RESTAURANTS_RESOURCE_GROUP_NAME="Restaurants-rg"
* RESTAURANTS_RESOURCE_GROUP_LOCATION="eastus"
* CLIENT_ID="8b1fe80d-d185-45dc-b711-6e1c6ad0b243"
* CLIENT_SECRET="9wB8Q~S2mlaN7.AI2ZH0tIcenSQ5uyLN-TNBzasz"
* TENANT_ID="339e2a15-710e-4162-ab7e-8d1199b663b9"
* AKS_CLUSTER_NAME="restaurants-aks"

7. Open **Bash** terminal from the **Azure portal** and run **az login** command, enter the **code** you get in the https://microsoft.com/devicelogin, complete the authentication and choose the relevant subscription
![image](https://github.com/user-attachments/assets/2e82b406-7135-4758-ae0c-350cf20241e1)

8. **Upload** all the files from **Terraform-aks-acr-restaurants** to Bash terminal in the Azure portal:
![image](https://github.com/user-attachments/assets/fcd7d2a2-c186-4db7-bfad-e68974d143c3)
![image](https://github.com/user-attachments/assets/6845b512-c252-42ce-9e89-3a4c0f2ada86)
![image](https://github.com/user-attachments/assets/b883fa5e-ba64-4b58-b5d1-07fe0314d318)

9. Run the following command and verify there are no errors:
* `chmod +x restaurants-installation.sh`
* `dos2unix restaurants-installation.sh`
* `./restaurants-installation.sh`

10. Create GitHub secrets + take the username and password of the ACR and update it in the secrets
![image](https://github.com/user-attachments/assets/03627b5f-b390-41cd-ad9b-70c781f5f64d)
The GitHub secrets names are:
* AZURE_ACR_PASSWORD
* AZURE_ACR_USERNAME
* AZURE_CREDENTIALS
The value of the AZURE_CREDENTIALS should be as the following:

{
	"clientId": "<Application (client) ID of restaurants-sp>",
	"clientSecret": "<restaurants-sp-secret from step 3>",
	"tenantId": "<Directory (tenant) ID of restaurants-sp>",
	"subscriptionId": "<Subscription ID>"
}

![image](https://github.com/user-attachments/assets/4887dd6a-5d50-4409-947c-ef3f09b8214d)

![image](https://github.com/user-attachments/assets/5f0154a7-092a-43a4-b20f-1d63b6ec4469)

10. Perform git push to trigger the CI/CD process

Add the **AcrPull** permission to the **restaurants-sp** service principal on the **restaurantsacr** Azure Container Registry
![image](https://github.com/user-attachments/assets/89140fb3-ecfe-47bc-a536-82bfb82839dc)
![image](https://github.com/user-attachments/assets/9efdc5fe-8071-436f-a2e6-ebdac20dd379)
or
![image](https://github.com/user-attachments/assets/e4a3265c-e9cb-4c89-8d42-c536ef831ffa)




find the external IP of the load balancer

Build the URL and test the application in the browser


