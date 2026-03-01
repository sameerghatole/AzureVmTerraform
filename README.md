# Azure Windows VM Terraform Deployment

This documentation provides a comprehensive guide for deploying a Windows Virtual Machine (VM) in Azure using Terraform.

## Prerequisites
- **Terraform**: Ensure Terraform is installed on your machine. You can download it from [terraform.io](https://www.terraform.io/downloads.html).
- **Azure Account**: You need an Azure account. Sign up at [Azure](https://azure.microsoft.com/en-us/free/).
- **Azure CLI**: Install the Azure Command Line Interface for managing Azure resources. Download it from [azure.com](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli).

## Setting Up Your Environment
1. **Authenticate with Azure**:
   ```bash
   az login
   ```
   This command will open a web browser for you to log into your Azure account. 

2. **Set your subscription (if needed)**:
   ```bash
   az account set --subscription "<Your Subscription Name>"
   ```

## Terraform Configuration
1. **Create a new directory for your Terraform scripts**:
   ```bash
   mkdir azure-vm-deployment
   cd azure-vm-deployment
   ```

2. **Create the `main.tf` file**:
   ```hcl
   provider "azurerm" {
     features {}
   }

   resource "azurerm_resource_group" "example" {
     name     = "example-resources"
     location = "West Europe"
   }

   resource "azurerm_network_interface" "example" {
     name                = "example-nic"
     location            = azurerm_resource_group.example.location
     resource_group_name = azurerm_resource_group.example.name

     ip_configuration {
       name                          = "example-ip"
       allocation_method             = "Dynamic"
       subnet_id                    = azurerm_subnet.example.id
     }
   }

   resource "azurerm_virtual_network" "example" {
     name                = "example-vnet"
     location            = azurerm_resource_group.example.location
     resource_group_name = azurerm_resource_group.example.name
     address_space      = ["10.0.0.0/16"]
   }

   resource "azurerm_subnet" "example" {
     name                 = "example-subnet"
     resource_group_name  = azurerm_resource_group.example.name
     virtual_network_name = azurerm_virtual_network.example.name
     address_prefix      = "10.0.1.0/24"
   }

   resource "azurerm_public_ip" "example" {
     name                = "example-public-ip"
     location            = azurerm_resource_group.example.location
     resource_group_name = azurerm_resource_group.example.name
     allocation_method   = "Dynamic"
   }

   resource "azurerm_windows_virtual_machine" "example" {
     name                = "examplevm"
     resource_group_name = azurerm_resource_group.example.name
     location            = azurerm_resource_group.example.location
     size               = "Standard_DS1_v2"
     admin_username     = "adminuser"
     admin_password     = "P@ssword1234!"
     network_interface_ids = [azurerm_network_interface.example.id]
     os_disk {
       caching              = "ReadWrite"
       create_option        = "FromImage"
     }
     source_image_reference {
       publisher = "MicrosoftWindowsServer"
       offer     = "WindowsServer"
       sku       = "2019-Datacenter"
       version   = "latest"
     }
   }
   ```

3. **Initialize Terraform**:
   Run the following command in your terminal:
   ```bash
   terraform init
   ```

4. **Plan the deployment**:
   ```bash
   terraform plan
   ```

5. **Apply the configuration**:
   ```bash
   terraform apply
   ```
   You will be prompted for input. Type `yes` to proceed.

## Managing Your Deployment
- **To destroy resources**:
   ```bash
   terraform destroy
   ```

## Conclusion
This guide provides the basic structure for deploying an Azure Windows VM using Terraform. For more advanced configurations and details, refer to the official [Terraform documentation](https://www.terraform.io/docs/index.html). 

## License
This project is licensed under the MIT License.