## What is Cloud? 
Years ago, all component of a system sat within a room or two, often within the company's headquarters in a room called data center.

Now some of those servers may sit off site. When they do, they're considered part of a cloud. 

### The main type of cloud Computing or models: 
![cloud-models](https://github.com/barialim/architecture/blob/master/cloud-computing-models.png)

#### IaaS
Is an instant computing infrastructure, provisioned (created), and managed over the internet by a cloud provider such as AWS, Azure etc. 

It helps you avoid having to purchase your own physical hardware (servers) and other data center infrastructure.   

Each resource (vm, storage, db) is offered as a separate service component, and you only rent a particular one for as long as you need it. 

Cloud computing provider such as AWS/Azure, manages the infrastructure, while you purchase, install, configure and manage your own software, operating systems, middleware and applications. 

[More...](https://azure.microsoft.com/en-gb/overview/what-is-iaas/)

#### PaaS

## What is Private Cloud? 

## What is Public Cloud? 

## Why is Private Cloud not good? 

## Why should org consider moving to Public Cloud? 

## Pros. Public Cloud 

## Cons. Public Cloud 

## What is Single Cloud Strategy?

## What is Multi Cloud Strategy?

## What is Hybrid Cloud? 
Hybrid cloud solution is when your application parts are running on both private and public cloud infrastructure. 

### Why would you consider Hybrid? 
- Reduce costs
- Downtime
- Security risk

hybrid cloud can be the perfect solution. You'll achieve all 3 goals with little hassle. 

### But What hybrid cloud architecture approach should you take?

**Flexibility** is key benefit of hybrid clouds. Companies can configure them in almost any manner, depending on their budget and goals. 

## Terminology 

- **Resource**: refers to instances of a services that you create like Virtual machines, storage, or database.  
- **Virtualization**: we use virtualization everyday when we access the cloud & cloud services. 
  * Today computers have tons of processing power; super fast CPU speed, fast RAM that's inexpensive, and tons of storage capacity. But is that computing power being used efficiently? Unfortunately, the answer is **NO!** when the hardware and processing power is under-utilized, and the electricity is wasted.
  * Virtualization solve this problem of under-utilized resources, by creating a virtualization layer between the hardware components and the users.
  * This enables the creation of Virtual Machines, which are virtual computers that can run in-multiples on a single-set of hardware. 
  * The **virtualization layer** creates virtual hardware components for the VM. As you can see that almost all VMs needs the same components/resources (_**CPU, RAM, NICs, Graphic card, Storage drive etc.**_). Virtualization takes those physically resources and turns them into virtual resources for the virtual machine. 
  * Many VMs can be created on _**single host computer**_: VM1 running Windows, and VM2 running Linux Ubuntu Distribution
  ![virtualization architecture](https://github.com/barialim/architecture/blob/master/virtualization-architecture.png)
  
  These VMs are on top of Virtualization Layer, which is being managed by _**VMWare Workstation**_. 
  * **Benefits**
    * Increase efficiency and multi-tasking, because you can run multiple VMs on a single host to maximize host resources. 
- **Stock Keeping Unit (SKU)**: is a product code use to search and identify stock on-hand within inventory lists, stock level, invoices or order forms. It's a term commonly used when talking about inventory management.
- **Azure Compute Units (ACU)**: is used to help with compute performance between different Azure series and size VMs e.g. a SKU A0 (extra small) having  a value of ACU/CPU 50.  