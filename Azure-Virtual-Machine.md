# Table of Content

## Moving VM from VNet1 to VNet

Suppose you had VNet1 is in RG1. VNet2 is in RG2. 

An administrator named Admin1 creates an Azure virtual machine named VM1 in RG1. VM1 uses a disk named Disk1 and connects to VNet1. Admin1 then installs a custom application in VM1.
You need to move the custom application to VNet2. The solution must minimize administrative effort.

❓ - Which two actions should you perform? 
  1. Delete VM1
  2. Create new VM in VNet2
 
🅰️ - You cannot move VMs between VNets. What we need to do is identify the disk used by the VM, delete the VM itself while retaining the disk, and recreate the VM in the target virtual network and then attach the original disk to it.

> Reference: [R1](https://blogs.technet.microsoft.com/canitpro/2014/06/16/step-by-step-move-a-vm-to-a-different-vnet-on-azure/), [R2](https://4sysops.com/archives/move-an-azure-vm-to-another-virtual-network-vnet/#migrate-an-azure-vm-between-vnets)