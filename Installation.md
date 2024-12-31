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
* RESTAURANTS_RESOURCE_GROUP_LOCATION="<Location>"
* CLIENT_ID="<Application (client) ID>"
* CLIENT_SECRET="<restaurants-sp-secret of restaurants-sp>"
* TENANT_ID="<Directory (tenant) ID of restaurants-sp>"
* AKS_CLUSTER_NAME="restaurants-aks"

7. Update the provider client_id = "<Application (client) ID>" in the **main.tf** Terraform file which was cloned from the repo

> > **Note: Do not change the variables that contain names**

8. Open **Bash** terminal from the **Azure portal** and run **az login** command, enter the **code** you get in the https://microsoft.com/devicelogin, complete the authentication and choose the relevant subscription
![image](https://github.com/user-attachments/assets/2e82b406-7135-4758-ae0c-350cf20241e1)

9. **Upload** all the files from **Terraform-aks-acr-restaurants** to Bash terminal in the Azure portal:
![image](https://github.com/user-attachments/assets/fcd7d2a2-c186-4db7-bfad-e68974d143c3)
![image](https://github.com/user-attachments/assets/6845b512-c252-42ce-9e89-3a4c0f2ada86)
![image](https://github.com/user-attachments/assets/b883fa5e-ba64-4b58-b5d1-07fe0314d318)

10. Run the following command and verify there are no errors:
* `chmod +x restaurants-installation.sh`
* `dos2unix restaurants-installation.sh`
* `./restaurants-installation.sh`

11. Create GitHub secrets + take the username and password of the ACR and update it in the secrets
![image](https://github.com/user-attachments/assets/03627b5f-b390-41cd-ad9b-70c781f5f64d)
The GitHub secrets names are:
* AZURE_ACR_PASSWORD
* AZURE_ACR_USERNAME
* AZURE_CREDENTIALS
The value of the AZURE_CREDENTIALS should be as the following:

![image](https://github.com/user-attachments/assets/6a17d5fc-cc20-411d-9f92-2d2a8d325383)


![image](https://github.com/user-attachments/assets/4887dd6a-5d50-4409-947c-ef3f09b8214d)

![image](https://github.com/user-attachments/assets/5f0154a7-092a-43a4-b20f-1d63b6ec4469)

12. Perform git push to trigger the CI/CD process

13. Find the restaurants-app service external IP by running: **kubectl get svc -n default**

![image](https://github.com/user-attachments/assets/5214e6c9-d439-401f-9478-d53c06f46804)
> > **Note:** This command will work if you installed **kubectl** and perform **Connect to restaurants-aks**

![image](https://github.com/user-attachments/assets/da67a167-229d-4dcc-8ed0-ec9a16a01048)

14. Build the URL as the following example and test the application in the browser

`http://<External IP>.nip.io/recommend?style=American&vegetarian=false`


