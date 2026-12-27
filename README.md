# Azure Virtual Machine with Bicep

Infrastructure as Code project that deploys a secure Ubuntu virtual machine on Microsoft Azure using Bicep.

## What this deploys
- Virtual Network (10.0.0.0/16) with a web subnet (10.0.1.0/24)
- Network Security Group allowing SSH (port 22)
- Network Interface with dynamic private IP
- Ubuntu 22.04 LTS VM (Standard_B1s) with managed OS disk

## Skills demonstrated
- Microsoft Azure (AZ-900)
- Bicep / Infrastructure as Code
- Azure networking: VNet, subnet, NSG, NIC
- Secure parameters for admin password (no password stored in code)

## How to deploy
```bash
az group create --name rg-shop --location eastus
az deployment group create --resource-group rg-shop --template-file main.bicep --parameters adminPassword='<your-strong-password>'
