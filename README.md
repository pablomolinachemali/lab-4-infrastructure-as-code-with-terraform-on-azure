# Lab 04 · Infrastructure as Code with Terraform on Azure

### Watch me build this lab!
🎬 [Watch the video walkthrough on Loom](https://www.loom.com/share/443e09e8edac44338f957536d2069ed8)

**Portfolio write-up by Pablo Molina Chemali** 

In this lab, I focused on a common cloud engineering task: adding one resource to an existing network and reviewing exactly what will change. The first deployment defines an Azure resource group, virtual network, and subnet. The second adds a network security group (NSG). Comparing the two Terraform plans shows how to spot an unexpected deletion or replacement before approving a change.

## Architecture

```mermaid
flowchart TD
    subgraph rg["rg-lab04-tf-pablo · East US"]
        subgraph net["vnet-terraform · 10.0.0.0/16"]
            subnet["snet-backend · 10.0.1.0/24"]
        end
        nsg["nsg-web · created on the second apply"]
    end
    shell["Azure Cloud Shell · Terraform CLI"]
    shell -->|"AzureRM provider"| rg
    shell -->|"Tracks resource IDs"| state["Local Terraform state in persistent storage"]
```

The subnet sits inside the VNet. The NSG sits alongside the VNet in the resource group. **Creating the NSG alone leaves the subnet unfiltered by that NSG.** The lab creates no association, custom security rules, or workloads. This distinction matters in a security review: finding an NSG in the resource inventory tells you it exists, while the association tells you where its rules take effect.

## 1. Prepare Azure Cloud Shell

Use an Azure subscription where you can create and delete a dedicated resource group and manage network resources. Open **Cloud Shell** in the Azure portal, choose **Bash**, and select persistent storage so the project and its local state survive a session restart. Keep Cloud Shell storage outside the lab group.

```bash
az account show --query '{subscription:name, id:id}' --output table
terraform version
mkdir -p ~/terraform-lab04
cd ~/terraform-lab04
```

Confirm the displayed subscription is the one you intend to use. Start with an empty project directory for a first deployment. If resuming the lab, return to the directory containing its existing state.

## 2. Define the network in `main.tf`

Run `code main.tf` in Cloud Shell, or use a terminal editor. Paste the following configuration and save it. Replace `pablo` with your lowercase name and choose an unused resource group name within your subscription. The provider constraint follows the original exercise and selects an AzureRM 3.x release.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-pablo"
  location = "East US"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

The subnet references the VNet by its Terraform address. That reference tells Terraform to create the VNet before the subnet and keeps the two names in sync if the configuration changes.

## 3. Review and deploy the baseline

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=baseline.tfplan
```

On a fresh deployment, expect **3 to add, 0 to change, 0 to destroy**. Read the names, region, and address ranges in the plan. Once they match the intended network, apply that exact plan:

```bash
terraform apply baseline.tfplan
terraform state list
```

Applying a saved plan starts immediately. The plan review above is your approval point. Terraform records the three resource addresses in its state. In the portal, open the lab resource group, select **vnet-terraform → Subnets**, and confirm that **snet-backend** has the prefix **10.0.1.0/24**. The subnet appears under its VNet in the portal even though Terraform tracks it as a separate resource.

## 4. Add one resource to the live configuration

Append this block to the same `main.tf` and save it:

```hcl
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

```bash
terraform fmt
terraform validate
terraform plan -out=add-nsg.tfplan
```

**Review checkpoint:** expect **1 to add, 0 to change, 0 to destroy**, with a create action for `azurerm_network_security_group.nsg`. Terraform refreshes tracked resources and compares them with the desired configuration. If the plan also proposes replacing the VNet or subnet, inspect those differences before applying.

```bash
terraform apply add-nsg.tfplan
terraform state list
terraform plan
```

### How to verify the result

| Check | Expected evidence | What it establishes |
|---|---|---|
| Incremental plan | Only the NSG has a create action | The planned update preserves the existing network. |
| State list after the second apply | Resource group, VNet, subnet, and NSG | Terraform tracks four resource addresses. |
| Portal → nsg-web → Subnets | No associated subnet | This NSG has no subnet-level enforcement point. |
| Final plan before cleanup | No changes | Azure’s tracked resources match the configuration at the time of the check. |

## 5. Clean up

From the same directory and subscription, run `terraform destroy`. Review the plan for **0 to add, 0 to change, 4 to destroy**. Confirm the group contains only lab resources, then type `yes` at the prompt. Run `terraform state list` again and verify that it returns no resource addresses. Refresh **Resource groups** in the portal to confirm the dedicated lab group is gone.

## Troubleshooting

| Symptom | What to check |
|---|---|
| The resource group already exists | Confirm the selected subscription, directory, and state. For a new lab, choose an unused name. |
| The second plan proposes creating everything again | Check `pwd`, `terraform workspace show`, and `terraform state list`. Return to the original directory and workspace before applying. |
| The second plan shows no change | Confirm the NSG block was saved to `main.tf`. If the NSG is already in state and matches the configuration, this is the expected result. |
| Apply stopped partway through | Read the Azure error, correct its cause, inspect the state list, and generate a fresh plan to see what remains. |

## What I would do differently

For a shared environment, I would store state in an access-controlled Azure Storage backend with locking so teammates can coordinate updates. I would commit the configuration and `.terraform.lock.hcl` to Git and exclude local state, its backups, saved plans, and the `.terraform/` directory.

If the goal were to **enforce a network policy**, my next change would define the required traffic rules, associate `nsg-web` with the intended subnet, and test one allowed flow and one denied flow against a workload. That would extend this exercise from provisioning a security resource to verifying a security control.

## References

- [HashiCorp · Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Microsoft Learn · Azure network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Microsoft Learn · Persist files in Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/persisting-shell-storage)
