# Installation:

## Pre prerequisites

Azure subscription

Copy the repo

Update the subscription id in the scripts

Copy the installation files to Bash terminal in the Azure portal

Run script and verify there are no errors

Create GitHub secrets + take the username and password of the ACR and update it in the secrets

Perform git push

Check the CI / CD process

find the external IP of the load balancer

Build the URL and test the application in the browser


`PS /home/raz> ls -ltr
total 52
drwxr-xr-x 3 raz raz  4096 Dec 28 07:50 Microsoft
-rw-r--r-- 1 raz raz  5098 Dec 28 08:01 aks-store-quickstart.yaml
-rw-r--r-- 1 raz raz  1972 Dec 28 08:01 main.tf
-rw-r--r-- 1 raz raz   951 Dec 28 08:01 outputs.tf
-rw-r--r-- 1 raz raz   403 Dec 28 08:01 providers.tf
-rw-r--r-- 1 raz raz 12359 Dec 28 08:01 run-terraform.sh
-rw-r--r-- 1 raz raz   620 Dec 28 08:01 ssh.tf
-rw-r--r-- 1 raz raz    77 Dec 28 08:01 terraform.tfvars
-rw-r--r-- 1 raz raz  1118 Dec 28 08:01 variables.tf
PS /home/raz> chmod +x ./run-terraform.sh                                                 
PS /home/raz> ./run-terraform.sh
### Running Terraform - START - Saturday, December 28, 2024 - 08:02:36
### Authenticating with Azure
[
  {
    "environmentName": "AzureCloud",
    "homeTenantId": "339e2a15-710e-4162-ab7e-8d1199b663b9",
    "id": "80fab2d0-ef24-4ff6-a7ed-02a816eee488",
    "isDefault": true,
    "managedByTenants": [],
    "name": "Raz subscription 1",
    "state": "Enabled",
    "tenantId": "339e2a15-710e-4162-ab7e-8d1199b663b9",
    "user": {
      "cloudShellID": true,
      "name": "live.com#raz.shoham207@gmail.com",
      "type": "user"
    }
  }
]
### Setting the Azure subscription
### Checking if the resource group DevOps-rg exists
### Creating resource group DevOps-rg
{
  "id": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg",
  "location": "eastus",
  "managedBy": null,
  "name": "DevOps-rg",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null,
  "type": "Microsoft.Resources/resourceGroups"
}
### Checking if the storage account restaurantstfstatesa exists
### Creating storage account restaurantstfstatesa
{
  "accessTier": "Hot",
  "accountMigrationInProgress": null,
  "allowBlobPublicAccess": false,
  "allowCrossTenantReplication": false,
  "allowSharedKeyAccess": null,
  "allowedCopyScope": null,
  "azureFilesIdentityBasedAuthentication": null,
  "blobRestoreStatus": null,
  "creationTime": "2024-12-28T08:02:52.108300+00:00",
  "customDomain": null,
  "defaultToOAuthAuthentication": null,
  "dnsEndpointType": null,
  "enableExtendedGroups": null,
  "enableHttpsTrafficOnly": true,
  "enableNfsV3": null,
  "encryption": {
    "encryptionIdentity": null,
    "keySource": "Microsoft.Storage",
    "keyVaultProperties": null,
    "requireInfrastructureEncryption": null,
    "services": {
      "blob": {
        "enabled": true,
        "keyType": "Account",
        "lastEnabledTime": "2024-12-28T08:02:52.248918+00:00"
      },
      "file": {
        "enabled": true,
        "keyType": "Account",
        "lastEnabledTime": "2024-12-28T08:02:52.248918+00:00"
      },
      "queue": null,
      "table": null
    }
  },
  "extendedLocation": null,
  "failoverInProgress": null,
  "geoReplicationStats": null,
  "id": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg/providers/Microsoft.Storage/storageAccounts/restaurantstfstatesa",
  "identity": null,
  "immutableStorageWithVersioning": null,
  "isHnsEnabled": null,
  "isLocalUserEnabled": null,
  "isSftpEnabled": null,
  "isSkuConversionBlocked": null,
  "keyCreationTime": {
    "key1": "2024-12-28T08:02:52.248918+00:00",
    "key2": "2024-12-28T08:02:52.248918+00:00"
  },
  "keyPolicy": null,
  "kind": "StorageV2",
  "largeFileSharesState": null,
  "lastGeoFailoverTime": null,
  "location": "eastus",
  "minimumTlsVersion": "TLS1_0",
  "name": "restaurantstfstatesa",
  "networkRuleSet": {
    "bypass": "AzureServices",
    "defaultAction": "Allow",
    "ipRules": [],
    "ipv6Rules": [],
    "resourceAccessRules": null,
    "virtualNetworkRules": []
  },
  "primaryEndpoints": {
    "blob": "https://restaurantstfstatesa.blob.core.windows.net/",
    "dfs": "https://restaurantstfstatesa.dfs.core.windows.net/",
    "file": "https://restaurantstfstatesa.file.core.windows.net/",
    "internetEndpoints": null,
    "microsoftEndpoints": null,
    "queue": "https://restaurantstfstatesa.queue.core.windows.net/",
    "table": "https://restaurantstfstatesa.table.core.windows.net/",
    "web": "https://restaurantstfstatesa.z13.web.core.windows.net/"
  },
  "primaryLocation": "eastus",
  "privateEndpointConnections": [],
  "provisioningState": "Succeeded",
  "publicNetworkAccess": null,
  "resourceGroup": "DevOps-rg",
  "routingPreference": null,
  "sasPolicy": null,
  "secondaryEndpoints": null,
  "secondaryLocation": null,
  "sku": {
    "name": "Standard_LRS",
    "tier": "Standard"
  },
  "statusOfPrimary": "available",
  "statusOfSecondary": null,
  "storageAccountSkuConversionStatus": null,
  "tags": {},
  "type": "Microsoft.Storage/storageAccounts"
}
### Getting storage account key
WARNING: [Warning] This output may compromise security by showing secrets. Learn more at: https://go.microsoft.com/fwlink/?linkid=2258669
### Checking if the storage container tfstate exists
### Creating storage container tfstate
{
  "created": true
}
### Checking if the resource group Restaurants-rg exists
### Creating resource group Restaurants-rg
{
  "id": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg",
  "location": "eastus",
  "managedBy": null,
  "name": "Restaurants-rg",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null,
  "type": "Microsoft.Resources/resourceGroups"
}
### Initializing Terraform - Saturday, December 28, 2024 - 08:03:22
Initializing the backend...

Successfully configured the backend "azurerm"! Terraform will automatically
use this backend unless the backend configuration changes.
Initializing provider plugins...
- Finding hashicorp/azurerm versions matching "~> 3.0"...
- Finding hashicorp/random versions matching "~> 3.0"...
- Finding hashicorp/time versions matching "0.9.1"...
- Finding azure/azapi versions matching "~> 1.5"...
- Installing hashicorp/azurerm v3.117.0...
- Installed hashicorp/azurerm v3.117.0 (signed by HashiCorp)
- Installing hashicorp/random v3.6.3...
- Installed hashicorp/random v3.6.3 (signed by HashiCorp)
- Installing hashicorp/time v0.9.1...
- Installed hashicorp/time v0.9.1 (signed by HashiCorp)
- Installing azure/azapi v1.15.0...
- Installed azure/azapi v1.15.0 (signed by a HashiCorp partner, key ID 6F0B91BDE98478CF)
Partner and community providers are signed by their developers.
If you'd like to know more about provider signing, you can read about it here:
https://www.terraform.io/docs/cli/plugins/signing.html
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
### Generating the SSH Public key
Generating public/private rsa key pair.
Created directory '/home/raz/.ssh'.
Your identification has been saved in /home/raz/.ssh/id_rsa
Your public key has been saved in /home/raz/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:So4To9MwZJazUCg7sLNvbVBUaBovHcLRnKwU+WXfatA raz@SandboxHost-638709600941741817
The key's randomart image is:
+---[RSA 4096]----+
| o+B +.          |
|+.*.X o          |
|++*@ + o .       |
|==+o= . E .      |
| ++oo ..S.       |
|. .= * .o        |
| .oo+ o.         |
|  o.o.           |
| . .             |
+----[SHA256]-----+
### Listing the current state
### Checking if DevOps-rg exists in the state
### Checking if Restaurants-rg exists in the state
### Importing existing resource groups into the state
azurerm_resource_group.restaurants_rg: Importing from ID "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg"...
azurerm_resource_group.restaurants_rg: Import prepared!
  Prepared azurerm_resource_group for import
azurerm_resource_group.restaurants_rg: Refreshing state... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg]
data.azurerm_resource_group.devops_rg: Reading...
data.azurerm_resource_group.devops_rg: Read complete after 0s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg]

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.

azurerm_resource_group.devops_rg: Importing from ID "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg"...
data.azurerm_resource_group.devops_rg: Reading...
azurerm_resource_group.devops_rg: Import prepared!
  Prepared azurerm_resource_group for import
azurerm_resource_group.devops_rg: Refreshing state... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg]
data.azurerm_resource_group.devops_rg: Read complete after 0s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg]
data.azurerm_storage_account.tfstate: Reading...
data.azurerm_storage_account.tfstate: Read complete after 1s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg/providers/Microsoft.Storage/storageAccounts/restaurantstfstatesa]

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.

### Creating an execution plan - Saturday, December 28, 2024 - 08:04:12
data.azurerm_resource_group.devops_rg: Reading...
azurerm_resource_group.restaurants_rg: Refreshing state... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg]
azurerm_resource_group.devops_rg: Refreshing state... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg]
data.azurerm_storage_account.tfstate: Reading...
data.azurerm_resource_group.devops_rg: Read complete after 0s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg]
data.azurerm_storage_account.tfstate: Read complete after 0s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg/providers/Microsoft.Storage/storageAccounts/restaurantstfstatesa]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create
-/+ destroy and then create replacement

Terraform will perform the following actions:

  # azapi_resource.ssh_public_key will be created
  + resource "azapi_resource" "ssh_public_key" {
      + body                      = jsonencode(
            {
              + properties = {
                  + publicKey = <<-EOT
                        ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDa5Ex2aS2GNaIvedhDM+9lueXYdXAhWbwal7ETh3F1zR/Nu2mS57hjKpVh/ixQTEoBA4unkiOR0Mx/WytNpY2Z7N18KYI7x3D52+N8PUp7xMqkLCLDIvLwXCIPhfbocqz/v1fx6lPippV/u2Vvzijk2JWr9Mg+eU0lpp8ioXWo64UdjmVqp4zLmPpoHh2+Hbs/fXJfcllrjj4PFq82Azxw1GOKBa2S+i+z7Xgcrrre1nypdZfUzIRSoCeHW+ZWpOOR8Q6KP/oEiF0e05EEB/Dnn8vDpMb/EKazK4Lfouh502316KIirYhAWq4uP0hwgYSZ7D43ke9GcxhiXZs/iZuku/QbSNv0dO3k2WeQGLWRc0/Myb8bkPAcP7wOTjqj7U0vyu/2otY8lNxatdRkZ0uzdMp6LvQ2QVxERWKhtl6mXOvrmJw0U3N5A1Bp94c8eP9jpQpD3/OhfXcqrkd6DD3Wx/6lNESHieYrk1QfTcPIuwoMvNULYYh9jYhhUy/5Gc/TnmF3LjozW7+lgRd1Btkz486M7nuk1RetLhW7dELd24q64ldzKVolebmKVTy5dO+1Js/XIbhKK/Dwd5xqEAcK1bdLaIf4XE1feLhDPXjbGido8mtlJaJLK1kj1sl8IyWF1tfR2t2v0BY8P47w0GAOnIGuQlDVTujtCNPVzQ1nnQ== raz@SandboxHost-638709600941741817
                    EOT
                }
            }
        )
      + id                        = (known after apply)
      + ignore_casing             = false
      + ignore_missing_property   = true
      + location                  = "eastus"
      + name                      = "devops-ssh-key"
      + output                    = (known after apply)
      + parent_id                 = "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg"
      + removing_special_chars    = false
      + schema_validation_enabled = true
      + type                      = "Microsoft.Compute/sshPublicKeys@2021-03-01"
    }

  # azurerm_container_registry.acr will be created
  + resource "azurerm_container_registry" "acr" {
      + admin_enabled                 = true
      + admin_password                = (sensitive value)
      + admin_username                = (known after apply)
      + encryption                    = (known after apply)
      + export_policy_enabled         = true
      + id                            = (known after apply)
      + location                      = "eastus"
      + login_server                  = (known after apply)
      + name                          = "restaurantsacr"
      + network_rule_bypass_option    = "AzureServices"
      + network_rule_set              = (known after apply)
      + public_network_access_enabled = true
      + resource_group_name           = "DevOps-rg"
      + retention_policy              = (known after apply)
      + sku                           = "Basic"
      + trust_policy                  = (known after apply)
      + zone_redundancy_enabled       = false
    }

  # azurerm_kubernetes_cluster.k8s will be created
  + resource "azurerm_kubernetes_cluster" "k8s" {
      + api_server_authorized_ip_ranges     = (known after apply)
      + current_kubernetes_version          = (known after apply)
      + dns_prefix                          = (known after apply)
      + fqdn                                = (known after apply)
      + http_application_routing_zone_name  = (known after apply)
      + id                                  = (known after apply)
      + image_cleaner_enabled               = false
      + image_cleaner_interval_hours        = 48
      + kube_admin_config                   = (sensitive value)
      + kube_admin_config_raw               = (sensitive value)
      + kube_config                         = (sensitive value)
      + kube_config_raw                     = (sensitive value)
      + kubernetes_version                  = (known after apply)
      + location                            = "eastus"
      + name                                = "restaurants-aks"
      + node_resource_group                 = (known after apply)
      + node_resource_group_id              = (known after apply)
      + oidc_issuer_url                     = (known after apply)
      + portal_fqdn                         = (known after apply)
      + private_cluster_enabled             = false
      + private_cluster_public_fqdn_enabled = false
      + private_dns_zone_id                 = (known after apply)
      + private_fqdn                        = (known after apply)
      + public_network_access_enabled       = true
      + resource_group_name                 = "restaurants-rg"
      + role_based_access_control_enabled   = true
      + run_command_enabled                 = true
      + sku_tier                            = "Free"
      + support_plan                        = "KubernetesOfficial"
      + workload_identity_enabled           = false

      + api_server_access_profile (known after apply)

      + auto_scaler_profile (known after apply)

      + default_node_pool {
          + kubelet_disk_type    = (known after apply)
          + max_pods             = (known after apply)
          + name                 = "agentpool"
          + node_count           = 1
          + node_labels          = (known after apply)
          + orchestrator_version = (known after apply)
          + os_disk_size_gb      = (known after apply)
          + os_disk_type         = "Managed"
          + os_sku               = (known after apply)
          + scale_down_mode      = "Delete"
          + type                 = "VirtualMachineScaleSets"
          + ultra_ssd_enabled    = false
          + vm_size              = "Standard_D2_v2"
          + workload_runtime     = (known after apply)
        }

      + identity {
          + principal_id = (known after apply)
          + tenant_id    = (known after apply)
          + type         = "SystemAssigned"
        }

      + kubelet_identity (known after apply)

      + linux_profile {
          + admin_username = "azureadmin"

          + ssh_key {
              + key_data = <<-EOT
                    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDa5Ex2aS2GNaIvedhDM+9lueXYdXAhWbwal7ETh3F1zR/Nu2mS57hjKpVh/ixQTEoBA4unkiOR0Mx/WytNpY2Z7N18KYI7x3D52+N8PUp7xMqkLCLDIvLwXCIPhfbocqz/v1fx6lPippV/u2Vvzijk2JWr9Mg+eU0lpp8ioXWo64UdjmVqp4zLmPpoHh2+Hbs/fXJfcllrjj4PFq82Azxw1GOKBa2S+i+z7Xgcrrre1nypdZfUzIRSoCeHW+ZWpOOR8Q6KP/oEiF0e05EEB/Dnn8vDpMb/EKazK4Lfouh502316KIirYhAWq4uP0hwgYSZ7D43ke9GcxhiXZs/iZuku/QbSNv0dO3k2WeQGLWRc0/Myb8bkPAcP7wOTjqj7U0vyu/2otY8lNxatdRkZ0uzdMp6LvQ2QVxERWKhtl6mXOvrmJw0U3N5A1Bp94c8eP9jpQpD3/OhfXcqrkd6DD3Wx/6lNESHieYrk1QfTcPIuwoMvNULYYh9jYhhUy/5Gc/TnmF3LjozW7+lgRd1Btkz486M7nuk1RetLhW7dELd24q64ldzKVolebmKVTy5dO+1Js/XIbhKK/Dwd5xqEAcK1bdLaIf4XE1feLhDPXjbGido8mtlJaJLK1kj1sl8IyWF1tfR2t2v0BY8P47w0GAOnIGuQlDVTujtCNPVzQ1nnQ== raz@SandboxHost-638709600941741817
                EOT
            }
        }

      + network_profile {
          + dns_service_ip          = (known after apply)
          + docker_bridge_cidr      = (known after apply)
          + ebpf_data_plane         = (known after apply)
          + ip_versions             = (known after apply)
          + load_balancer_sku       = "standard"
          + network_data_plane      = (known after apply)
          + network_mode            = (known after apply)
          + network_plugin          = "kubenet"
          + network_policy          = (known after apply)
          + outbound_ip_address_ids = (known after apply)
          + outbound_ip_prefix_ids  = (known after apply)
          + outbound_type           = "loadBalancer"
          + pod_cidr                = (known after apply)
          + pod_cidrs               = (known after apply)
          + service_cidr            = (known after apply)
          + service_cidrs           = (known after apply)

          + load_balancer_profile (known after apply)

          + nat_gateway_profile (known after apply)
        }

      + windows_profile (known after apply)
    }

  # azurerm_resource_group.restaurants_rg must be replaced
-/+ resource "azurerm_resource_group" "restaurants_rg" {
      ~ id         = "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg" -> (known after apply)
      ~ name       = "Restaurants-rg" -> "restaurants-rg" # forces replacement
      - tags       = {} -> null
        # (2 unchanged attributes hidden)
    }

  # random_pet.azurerm_kubernetes_cluster_dns_prefix will be created
  + resource "random_pet" "azurerm_kubernetes_cluster_dns_prefix" {
      + id        = (known after apply)
      + length    = 2
      + separator = "-"
    }

Plan: 5 to add, 0 to change, 1 to destroy.

Changes to Outputs:
  + client_certificate      = (sensitive value)
  + client_key              = (sensitive value)
  + cluster_ca_certificate  = (sensitive value)
  + cluster_password        = (sensitive value)
  + cluster_username        = (sensitive value)
  + host                    = (sensitive value)
  + key_data                = <<-EOT
        ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDa5Ex2aS2GNaIvedhDM+9lueXYdXAhWbwal7ETh3F1zR/Nu2mS57hjKpVh/ixQTEoBA4unkiOR0Mx/WytNpY2Z7N18KYI7x3D52+N8PUp7xMqkLCLDIvLwXCIPhfbocqz/v1fx6lPippV/u2Vvzijk2JWr9Mg+eU0lpp8ioXWo64UdjmVqp4zLmPpoHh2+Hbs/fXJfcllrjj4PFq82Azxw1GOKBa2S+i+z7Xgcrrre1nypdZfUzIRSoCeHW+ZWpOOR8Q6KP/oEiF0e05EEB/Dnn8vDpMb/EKazK4Lfouh502316KIirYhAWq4uP0hwgYSZ7D43ke9GcxhiXZs/iZuku/QbSNv0dO3k2WeQGLWRc0/Myb8bkPAcP7wOTjqj7U0vyu/2otY8lNxatdRkZ0uzdMp6LvQ2QVxERWKhtl6mXOvrmJw0U3N5A1Bp94c8eP9jpQpD3/OhfXcqrkd6DD3Wx/6lNESHieYrk1QfTcPIuwoMvNULYYh9jYhhUy/5Gc/TnmF3LjozW7+lgRd1Btkz486M7nuk1RetLhW7dELd24q64ldzKVolebmKVTy5dO+1Js/XIbhKK/Dwd5xqEAcK1bdLaIf4XE1feLhDPXjbGido8mtlJaJLK1kj1sl8IyWF1tfR2t2v0BY8P47w0GAOnIGuQlDVTujtCNPVzQ1nnQ== raz@SandboxHost-638709600941741817
    EOT
  + kube_config             = (sensitive value)
  + kubernetes_cluster_name = "restaurants-aks"
  ~ resource_group_name     = "Restaurants-rg" -> "restaurants-rg"

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "tfplan"
### Applying the execution plan - Saturday, December 28, 2024 - 08:04:24
random_pet.azurerm_kubernetes_cluster_dns_prefix: Creating...
random_pet.azurerm_kubernetes_cluster_dns_prefix: Creation complete after 0s [id=massive-octopus]
azurerm_resource_group.restaurants_rg: Destroying... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/Restaurants-rg]
azurerm_container_registry.acr: Creating...
azapi_resource.ssh_public_key: Creating...
azapi_resource.ssh_public_key: Creation complete after 2s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg/providers/Microsoft.Compute/sshPublicKeys/devops-ssh-key]
azurerm_resource_group.restaurants_rg: Still destroying... [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-...16eee488/resourceGroups/Restaurants-rg, 10s elapsed]
azurerm_container_registry.acr: Still creating... [10s elapsed]
azurerm_resource_group.restaurants_rg: Destruction complete after 18s
azurerm_resource_group.restaurants_rg: Creating...
azurerm_container_registry.acr: Still creating... [20s elapsed]
azurerm_container_registry.acr: Creation complete after 24s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/DevOps-rg/providers/Microsoft.ContainerRegistry/registries/restaurantsacr]
azurerm_resource_group.restaurants_rg: Still creating... [10s elapsed]
azurerm_resource_group.restaurants_rg: Creation complete after 11s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/restaurants-rg]
azurerm_kubernetes_cluster.k8s: Creating...
azurerm_kubernetes_cluster.k8s: Still creating... [10s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [20s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [30s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [40s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [50s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m0s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m10s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m20s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m30s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m40s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [1m50s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m0s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m10s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m20s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m30s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m40s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [2m50s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [3m0s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [3m10s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [3m20s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [3m30s elapsed]
azurerm_kubernetes_cluster.k8s: Still creating... [3m40s elapsed]
azurerm_kubernetes_cluster.k8s: Creation complete after 3m50s [id=/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/restaurants-rg/providers/Microsoft.ContainerService/managedClusters/restaurants-aks]

Apply complete! Resources: 5 added, 0 changed, 1 destroyed.

Outputs:

client_certificate = <sensitive>
client_key = <sensitive>
cluster_ca_certificate = <sensitive>
cluster_password = <sensitive>
cluster_username = <sensitive>
host = <sensitive>
key_data = <<EOT
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDa5Ex2aS2GNaIvedhDM+9lueXYdXAhWbwal7ETh3F1zR/Nu2mS57hjKpVh/ixQTEoBA4unkiOR0Mx/WytNpY2Z7N18KYI7x3D52+N8PUp7xMqkLCLDIvLwXCIPhfbocqz/v1fx6lPippV/u2Vvzijk2JWr9Mg+eU0lpp8ioXWo64UdjmVqp4zLmPpoHh2+Hbs/fXJfcllrjj4PFq82Azxw1GOKBa2S+i+z7Xgcrrre1nypdZfUzIRSoCeHW+ZWpOOR8Q6KP/oEiF0e05EEB/Dnn8vDpMb/EKazK4Lfouh502316KIirYhAWq4uP0hwgYSZ7D43ke9GcxhiXZs/iZuku/QbSNv0dO3k2WeQGLWRc0/Myb8bkPAcP7wOTjqj7U0vyu/2otY8lNxatdRkZ0uzdMp6LvQ2QVxERWKhtl6mXOvrmJw0U3N5A1Bp94c8eP9jpQpD3/OhfXcqrkd6DD3Wx/6lNESHieYrk1QfTcPIuwoMvNULYYh9jYhhUy/5Gc/TnmF3LjozW7+lgRd1Btkz486M7nuk1RetLhW7dELd24q64ldzKVolebmKVTy5dO+1Js/XIbhKK/Dwd5xqEAcK1bdLaIf4XE1feLhDPXjbGido8mtlJaJLK1kj1sl8IyWF1tfR2t2v0BY8P47w0GAOnIGuQlDVTujtCNPVzQ1nnQ== raz@SandboxHost-638709600941741817

EOT
kube_config = <sensitive>
kubernetes_cluster_name = "restaurants-aks"
resource_group_name = "restaurants-rg"
### Getting the Kubernetes configuration from the Terraform state
### Remove << EOT and EOT from the azurek8s file
### Setting an environment variable so kubectl can pick up the correct config
### Verifying the health of the cluster using the kubectl get nodes command
NAME                                STATUS   ROLES    AGE   VERSION
aks-agentpool-41598126-vmss000000   Ready    <none>   84s   v1.30.6
### Attaching the Azure Container Registry to the AKS cluster - Saturday, December 28, 2024 - 08:09:00
AAD role propagation done[############################################]  100.0000%keyvaultid: None, enable_kv: None
{
  "aadProfile": null,
  "addonProfiles": null,
  "agentPoolProfiles": [
    {
      "availabilityZones": null,
      "capacityReservationGroupId": null,
      "count": 1,
      "creationData": null,
      "currentOrchestratorVersion": "1.30.6",
      "enableAutoScaling": false,
      "enableEncryptionAtHost": false,
      "enableFips": false,
      "enableNodePublicIp": false,
      "enableUltraSsd": false,
      "gpuInstanceProfile": null,
      "hostGroupId": null,
      "kubeletConfig": null,
      "kubeletDiskType": "OS",
      "linuxOsConfig": null,
      "maxCount": null,
      "maxPods": 110,
      "minCount": null,
      "mode": "System",
      "name": "agentpool",
      "networkProfile": null,
      "nodeImageVersion": "AKSUbuntu-2204containerd-202412.10.0",
      "nodeLabels": null,
      "nodePublicIpPrefixId": null,
      "nodeTaints": null,
      "orchestratorVersion": "1.30",
      "osDiskSizeGb": 128,
      "osDiskType": "Managed",
      "osSku": "Ubuntu",
      "osType": "Linux",
      "podSubnetId": null,
      "powerState": {
        "code": "Running"
      },
      "provisioningState": "Succeeded",
      "proximityPlacementGroupId": null,
      "scaleDownMode": "Delete",
      "scaleSetEvictionPolicy": null,
      "scaleSetPriority": null,
      "securityProfile": {
        "enableSecureBoot": false,
        "enableVtpm": false
      },
      "spotMaxPrice": null,
      "tags": null,
      "type": "VirtualMachineScaleSets",
      "upgradeSettings": {
        "drainTimeoutInMinutes": null,
        "maxSurge": "10%",
        "nodeSoakDurationInMinutes": null
      },
      "vmSize": "Standard_D2_v2",
      "vnetSubnetId": null,
      "windowsProfile": null,
      "workloadRuntime": null
    }
  ],
  "apiServerAccessProfile": null,
  "autoScalerProfile": null,
  "autoUpgradeProfile": {
    "nodeOsUpgradeChannel": "NodeImage",
    "upgradeChannel": "none"
  },
  "azureMonitorProfile": {
    "metrics": {
      "enabled": false,
      "kubeStateMetrics": {
        "metricAnnotationsAllowList": null,
        "metricLabelsAllowlist": null
      }
    }
  },
  "azurePortalFqdn": "massive-octopus-2lq7jkvs.portal.hcp.eastus.azmk8s.io",
  "currentKubernetesVersion": "1.30.6",
  "disableLocalAccounts": false,
  "diskEncryptionSetId": null,
  "dnsPrefix": "massive-octopus",
  "enablePodSecurityPolicy": null,
  "enableRbac": true,
  "extendedLocation": null,
  "fqdn": "massive-octopus-2lq7jkvs.hcp.eastus.azmk8s.io",
  "fqdnSubdomain": null,
  "httpProxyConfig": null,
  "id": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourcegroups/restaurants-rg/providers/Microsoft.ContainerService/managedClusters/restaurants-aks",
  "identity": {
    "delegatedResources": null,
    "principalId": "93abb058-08f6-420b-8fe3-f7dd3bdd7403",
    "tenantId": "339e2a15-710e-4162-ab7e-8d1199b663b9",
    "type": "SystemAssigned",
    "userAssignedIdentities": null
  },
  "identityProfile": {
    "kubeletidentity": {
      "clientId": "b24d5662-902e-40b4-b535-569630fbf41b",
      "objectId": "3f084948-8229-4c31-8364-99def5bcd311",
      "resourceId": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourcegroups/MC_restaurants-rg_restaurants-aks_eastus/providers/Microsoft.ManagedIdentity/userAssignedIdentities/restaurants-aks-agentpool"
    }
  },
  "ingressProfile": null,
  "kubernetesVersion": "1.30",
  "linuxProfile": {
    "adminUsername": "azureadmin",
    "ssh": {
      "publicKeys": [
        {
          "keyData": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDa5Ex2aS2GNaIvedhDM+9lueXYdXAhWbwal7ETh3F1zR/Nu2mS57hjKpVh/ixQTEoBA4unkiOR0Mx/WytNpY2Z7N18KYI7x3D52+N8PUp7xMqkLCLDIvLwXCIPhfbocqz/v1fx6lPippV/u2Vvzijk2JWr9Mg+eU0lpp8ioXWo64UdjmVqp4zLmPpoHh2+Hbs/fXJfcllrjj4PFq82Azxw1GOKBa2S+i+z7Xgcrrre1nypdZfUzIRSoCeHW+ZWpOOR8Q6KP/oEiF0e05EEB/Dnn8vDpMb/EKazK4Lfouh502316KIirYhAWq4uP0hwgYSZ7D43ke9GcxhiXZs/iZuku/QbSNv0dO3k2WeQGLWRc0/Myb8bkPAcP7wOTjqj7U0vyu/2otY8lNxatdRkZ0uzdMp6LvQ2QVxERWKhtl6mXOvrmJw0U3N5A1Bp94c8eP9jpQpD3/OhfXcqrkd6DD3Wx/6lNESHieYrk1QfTcPIuwoMvNULYYh9jYhhUy/5Gc/TnmF3LjozW7+lgRd1Btkz486M7nuk1RetLhW7dELd24q64ldzKVolebmKVTy5dO+1Js/XIbhKK/Dwd5xqEAcK1bdLaIf4XE1feLhDPXjbGido8mtlJaJLK1kj1sl8IyWF1tfR2t2v0BY8P47w0GAOnIGuQlDVTujtCNPVzQ1nnQ== raz@SandboxHost-638709600941741817\n"
        }
      ]
    }
  },
  "location": "eastus",
  "maxAgentPools": 100,
  "metricsProfile": {
    "costAnalysis": {
      "enabled": false
    }
  },
  "name": "restaurants-aks",
  "networkProfile": {
    "dnsServiceIp": "10.0.0.10",
    "ipFamilies": [
      "IPv4"
    ],
    "loadBalancerProfile": {
      "allocatedOutboundPorts": null,
      "backendPoolType": "nodeIPConfiguration",
      "effectiveOutboundIPs": [
        {
          "id": "/subscriptions/80fab2d0-ef24-4ff6-a7ed-02a816eee488/resourceGroups/MC_restaurants-rg_restaurants-aks_eastus/providers/Microsoft.Network/publicIPAddresses/12947ee6-75e8-46d2-ba0e-08e016193877",
          "resourceGroup": "MC_restaurants-rg_restaurants-aks_eastus"
        }
      ],
      "enableMultipleStandardLoadBalancers": null,
      "idleTimeoutInMinutes": null,
      "managedOutboundIPs": {
        "count": 1,
        "countIpv6": null
      },
      "outboundIPs": null,
      "outboundIpPrefixes": null
    },
    "loadBalancerSku": "standard",
    "natGatewayProfile": null,
    "networkDataplane": null,
    "networkMode": null,
    "networkPlugin": "kubenet",
    "networkPluginMode": null,
    "networkPolicy": "none",
    "outboundType": "loadBalancer",
    "podCidr": "10.244.0.0/16",
    "podCidrs": [
      "10.244.0.0/16"
    ],
    "serviceCidr": "10.0.0.0/16",
    "serviceCidrs": [
      "10.0.0.0/16"
    ]
  },
  "nodeResourceGroup": "MC_restaurants-rg_restaurants-aks_eastus",
  "oidcIssuerProfile": {
    "enabled": false,
    "issuerUrl": null
  },
  "podIdentityProfile": null,
  "powerState": {
    "code": "Running"
  },
  "privateFqdn": null,
  "privateLinkResources": null,
  "provisioningState": "Succeeded",
  "publicNetworkAccess": null,
  "resourceGroup": "restaurants-rg",
  "resourceUid": "676fb1394a85630001e16e1e",
  "securityProfile": {
    "azureKeyVaultKms": null,
    "defender": null,
    "imageCleaner": {
      "enabled": false,
      "intervalHours": 48
    },
    "workloadIdentity": null
  },
  "serviceMeshProfile": null,
  "servicePrincipalProfile": {
    "clientId": "msi",
    "secret": null
  },
  "sku": {
    "name": "Base",
    "tier": "Free"
  },
  "storageProfile": {
    "blobCsiDriver": null,
    "diskCsiDriver": {
      "enabled": true
    },
    "fileCsiDriver": {
      "enabled": true
    },
    "snapshotController": {
      "enabled": true
    }
  },
  "supportPlan": "KubernetesOfficial",
  "systemData": null,
  "tags": null,
  "type": "Microsoft.ContainerService/ManagedClusters",
  "upgradeSettings": null,
  "windowsProfile": null,
  "workloadAutoScalerProfile": {
    "keda": null,
    "verticalPodAutoscaler": null
  }
}
### Checking the health of the Azure Container Registry - Saturday, December 28, 2024 - 08:11:44
Environment checks are not supported in Azure Cloud Shell.
DNS lookup to restaurantsacr.azurecr.io at IP 20.62.128.11 : OK
Challenge endpoint https://restaurantsacr.azurecr.io/v2/ : OK
Fetch refresh token for registry 'restaurantsacr.azurecr.io' : OK
Fetch access token for registry 'restaurantsacr.azurecr.io' : OK

Please refer to https://aka.ms/acr/health-check for more information.
### Creating a Kubernetes secret for the ACR credentials - Saturday, December 28, 2024 - 08:11:48
WARNING: [Warning] This output may compromise security by showing secrets. Learn more at: https://go.microsoft.com/fwlink/?linkid=2258669
### Creating the ACR SECRET
### Applying the ACR SECRET into the AKS
secret/acr-secret created
### Installing NGINX Ingress Controller - Saturday, December 28, 2024 - 08:11:58
"ingress-nginx" has been added to your repositories
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "ingress-nginx" chart repository
Update Complete. ⎈Happy Helming!⎈
NAME: nginx-ingress
LAST DEPLOYED: Sat Dec 28 08:12:00 2024
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
The ingress-nginx controller has been installed.
It may take a few minutes for the load balancer IP to be available.
You can watch the status by running 'kubectl get service --namespace default nginx-ingress-ingress-nginx-controller --output wide --watch'

An example Ingress that makes use of the controller:
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: example
    namespace: foo
  spec:
    ingressClassName: nginx
    rules:
      - host: www.example.com
        http:
          paths:
            - pathType: Prefix
              backend:
                service:
                  name: exampleService
                  port:
                    number: 80
              path: /
    # This section is only required if TLS is to be enabled for the Ingress
    tls:
      - hosts:
        - www.example.com
        secretName: example-tls

If TLS is enabled for the Ingress, a Secret containing the certificate and key must also be provided:

  apiVersion: v1
  kind: Secret
  metadata:
    name: example-tls
    namespace: foo
  data:
    tls.crt: <base64 encoded cert>
    tls.key: <base64 encoded key>
  type: kubernetes.io/tls
### Installing Cert-Manager
customresourcedefinition.apiextensions.k8s.io/certificaterequests.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/challenges.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/issuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/orders.acme.cert-manager.io created
namespace/cert-manager created
serviceaccount/cert-manager-cainjector created
serviceaccount/cert-manager created
serviceaccount/cert-manager-webhook created
clusterrole.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrole.rbac.authorization.k8s.io/cert-manager-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-edit created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrole.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
role.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
role.rbac.authorization.k8s.io/cert-manager:leaderelection created
role.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
rolebinding.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
service/cert-manager created
service/cert-manager-webhook created
deployment.apps/cert-manager-cainjector created
deployment.apps/cert-manager created
deployment.apps/cert-manager-webhook created
mutatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
### Getting the External IP from a LoadBalancer service
### Getting the restaurants-app-tls full name
### Creating the Ingress Configuration
### Creating ClusterIssuer - Saturday, December 28, 2024 - 08:12:43
Error from server (InternalError): error when creating "restaurants-app-clusterissuer.yaml": Internal error occurred: failed calling webhook "webhook.cert-manager.io": failed to call webhook: Post "https://cert-manager-webhook.cert-manager.svc:443/mutate?timeout=10s": no endpoints available for service "cert-manager-webhook"
### Creating the Certificate Configuration
### Replace your-ip-address with the value of 48.216.198.72 and restaurants-app-tls with the value of 
### Applying the updated INGRESS_CONFIG and CERTIFICATE_CONFIG into the AKS
ingress.networking.k8s.io/restaurants-app-ingress created
error: error when retrieving current configuration of:
Resource: "cert-manager.io/v1, Resource=certificates", GroupVersionKind: "cert-manager.io/v1, Kind=Certificate"
Name: "", Namespace: "default"
from server for: "STDIN": resource name may not be empty
### Authenticating with the AKS cluster
A different object named restaurants-aks already exists in your kubeconfig file.
Overwrite? (y/n): y
Merged "restaurants-aks" as current context in ./azurek8s
### Verifying authentication
NAME                                STATUS   ROLES    AGE     VERSION
aks-agentpool-41598126-vmss000000   Ready    <none>   5m40s   v1.30.6
### Patching the Ingress resource
ingress.networking.k8s.io/restaurants-app-ingress patched (no change)
#####################################################################################################
## The URL for the application is: https://48.216.198.72/recommend?style=American&vegetarian=false ##
####################### Replcae style and vegetarian with the desired values ########################
#####################################################################################################


### Running Terraform - END - Saturday, December 28, 2024 - 08:13:16
### Total Duration: 0 hours, 10 minutes, and 40 seconds
PS /home/raz> `

openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/<External IP>"
