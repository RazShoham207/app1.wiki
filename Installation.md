# Installation:

## Prerequisites

Before you start the installation:
1. Verify you have the **Azure Subscription ID**
2. Clone the [RazShoham207/app1 repository from GitHub](https://github.com/RazShoham207/app1), by running: `git clone https://github.com/RazShoham207/app1.git`
3. Add **App registration** in the Microsoft Entra ID
* Login to the [Azure portal](https://portal.azure.com/#home)
* Select [Microsoft Entra ID](https://portal.azure.com/#view/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/~/Overview)
* Select **Add** --> **App registration**
![image](https://github.com/user-attachments/assets/93dc7292-74bb-48e2-882e-2b2fd2becef4)
* In the **Name** field write: **restaurants-sp**
* Select the proper **Supported account types** for you or keep the default and click on 
![image](https://github.com/user-attachments/assets/b2ad127b-f34f-4955-914d-8d3c60a13117)

**Note:** The secret value can be copied only at this stage. Copy and save it for future use.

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

`az login`

`az role assignment create --assignee $CLIENT_ID --role Owner --scope /subscriptions/$SUBSCRIPTION_ID`

* Go to the Azure Portal and sign in
* Navigate to your Subscription
* Click on **Access control (IAM)**
* Click on **Add** and then select **Add role assignment**
* Select **Contributor** rule in the **Privileged administrator roles** tab and click **Next**
![image](https://github.com/user-attachments/assets/3a7127f8-714a-473e-b448-dfceebddf4e1)
* Select **Azure AD user, group, or service principal** and click on the 
![image](https://github.com/user-attachments/assets/d8dfbe5f-6a50-4184-bd53-dfda13c0fb8b)
link
* Search for the **restaurants-sp** Service Principal, select it and click on 
![image](https://github.com/user-attachments/assets/ffdf0546-48be-470d-a5d5-a9b9d6aed8c5)
![image](https://github.com/user-attachments/assets/7f3c860f-8677-44b0-a9bf-efa60854bf0e)
* Click on **Next**
* Click on the ![image](https://github.com/user-attachments/assets/92062f12-44f0-4547-839c-4a48c75ef2bc)
* Click on **Add** and then select **Add role assignment**
* Select **User Access Administrator** rule in the **Privileged administrator roles** tab and click **Next**
![image](https://github.com/user-attachments/assets/c81f4543-9d3d-4a07-854f-35e49ab9b19e)
* Select **Azure AD user, group, or service principal** and click on the 
![image](https://github.com/user-attachments/assets/d8dfbe5f-6a50-4184-bd53-dfda13c0fb8b)
link
* Search for the **restaurants-sp** Service Principal, select it and click on 
![image](https://github.com/user-attachments/assets/ffdf0546-48be-470d-a5d5-a9b9d6aed8c5)
![image](https://github.com/user-attachments/assets/d6b14fab-eaa2-4a1b-bff9-59fe919d2b8b)
* Click on **Next**
* Select **Allow user to assign all roles except privileged administrator roles Owner, UAA, RBAC (Recommended) ** and click **Next**
* Click on the ![image](https://github.com/user-attachments/assets/92062f12-44f0-4547-839c-4a48c75ef2bc)




 

Save the role assignment.

6. Update the following variables in the **run-terraform.sh** script file which was cloned from the repo:

* SUBSCRIPTION_ID="80fab2d0-ef24-4ff6-a7ed-02a816eee488"
* DEVOPS_RESOURCE_GROUP_NAME="DevOps-rg"
* STORAGE_ACCOUNT_NAME="restaurantstfstatesa"
* CONTAINER_NAME="tfstate"
* RESTAURANTS_RESOURCE_GROUP_NAME="Restaurants-rg"
* CLIENT_ID="8b1fe80d-d185-45dc-b711-6e1c6ad0b243" (Appears as **Application (client) ID**)
* CLIENT_SECRET_ID="6c3d77d3-38b1-43cd-87cb-6130a3fe1766"
* TENANT_ID="339e2a15-710e-4162-ab7e-8d1199b663b9" (Appears as **Directory (tenant) ID**)

 




Update the subscription id in the scripts

7. Open Bash terminal from the Azure portal and run **az login** command
![image](https://github.com/user-attachments/assets/2e82b406-7135-4758-ae0c-350cf20241e1)



Copy the installation files to Bash terminal in the Azure portal:
![image](https://github.com/user-attachments/assets/fcd7d2a2-c186-4db7-bfad-e68974d143c3)
![image](https://github.com/user-attachments/assets/6845b512-c252-42ce-9e89-3a4c0f2ada86)
![image](https://github.com/user-attachments/assets/b883fa5e-ba64-4b58-b5d1-07fe0314d318)



Run script and verify there are no errors

Create GitHub secrets + take the username and password of the ACR and update it in the secrets
![image](https://github.com/user-attachments/assets/03627b5f-b390-41cd-ad9b-70c781f5f64d)

![image](https://github.com/user-attachments/assets/5f0154a7-092a-43a4-b20f-1d63b6ec4469)
![image](https://github.com/user-attachments/assets/4887dd6a-5d50-4409-947c-ef3f09b8214d)



Perform git push

Check the CI / CD process

Add the **AcrPull** permission to the **restaurants-sp** service principal on the **restaurantsacr** Azure Container Registry
![image](https://github.com/user-attachments/assets/89140fb3-ecfe-47bc-a536-82bfb82839dc)
![image](https://github.com/user-attachments/assets/9efdc5fe-8071-436f-a2e6-ebdac20dd379)
or
![image](https://github.com/user-attachments/assets/e4a3265c-e9cb-4c89-8d42-c536ef831ffa)




find the external IP of the load balancer

Build the URL and test the application in the browser


