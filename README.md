# Terraform on Azure: SQL database and network lab

Terraform configuration that provisions an Azure SQL Server and database with auditing, a Log Analytics workspace, and a virtual network with a subnet and network security group. Built as a lab in a cloud services publishing course (2022).

## What it creates

| File | Resources |
| --- | --- |
| `terraforming/provider.tf` | `azurerm` provider, version 3.33.0 |
| `terraforming/SQLServer.tf` | Azure SQL Server, a firewall rule for one client IP, extended auditing to Azure Monitor, a network security group with inbound RDP (3389) and HTTP (80) rules, a virtual network (`10.0.0.0/16`) and subnet (`10.0.1.0/24`) |
| `terraforming/SQLDB.tf` | Basic-tier SQL database (2 GB) |
| `terraforming/analytics_ws.tf` | Log Analytics workspace (30-day retention) |
| `terraforming/locals.tf` | Resource group name and location shared by the resources |

`terraforming/LabWebApp.pdf` contains the lab instructions.

## How to run

```bash
cd terraforming
az login
terraform init
terraform plan -out main.tfplan
terraform apply main.tfplan
```

Provide the Azure credentials through `az login` or the `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID`, `ARM_CLIENT_ID` and `ARM_CLIENT_SECRET` environment variables, and the SQL administrator password through a variable, rather than in the `.tf` files.

## Status

Course lab, not maintained. The configuration refers to a resource group `azurerm_resource_group.HZlab1` that is not defined in these files, so a resource group block must be added before it will plan. The committed state file shows that the resources have been destroyed.
