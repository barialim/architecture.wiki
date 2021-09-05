# Table of Content

## Migrate an VM to another subnet
Within a virtual network, it is trivially easy to move a Windows Server or Linux VM between subnets. Let us count the ways:

- Azure portal
- Azure PowerShell
- Azure CLI v2.0
- Azure software development kits (SDKs)

🅰️ - In the Azure portal, for example, browse to a virtual machine's virtual network interface card (vNIC) configuration blade. Once there, navigate to the IP configurations settings blade. The Subnet drop-down list box makes it easy to move between subnets within a single Vnet.

> Reference: [R1](https://4sysops.com/archives/move-an-azure-vm-to-another-virtual-network-vnet/#migrate-an-azure-vm-to-another-subnet)

REST API
## Migrate an VM between VNets

Suppose you had VNet1 is in RG1. VNet2 is in RG2. 

An administrator named Admin1 creates an Azure virtual machine named VM1 in RG1. VM1 uses a disk named Disk1 and connects to VNet1. Admin1 then installs a custom application in VM1.
You need to move the custom application to VNet2. The solution must minimize administrative effort.

❓ - Which two actions should you perform? 
  1. Delete VM1
  2. Create new VM in VNet2
 
🅰️ - You cannot move VMs between VNets. What we need to do is identify the disk used by the VM, delete the VM itself while retaining the disk, and recreate the VM in the target virtual network and then attach the original disk to it.

> Reference: [R1](https://blogs.technet.microsoft.com/canitpro/2014/06/16/step-by-step-move-a-vm-to-a-different-vnet-on-azure/), [R2](https://4sysops.com/archives/move-an-azure-vm-to-another-virtual-network-vnet/#migrate-an-azure-vm-between-vnets)