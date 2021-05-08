# Table of Content 
- [Availability Set](#availability-set)
- [Availability Zone](#availability-zone)

## Basic Architecture of Azure

![redundancy-diagram](https://github.com/barialim/architecture/blob/master/redundency-diagram.png)

**Sourced** from K21Academy

## Region 
A region is a set of Data centers deployed within a latency-defined perimeter and connected through a dedicated regional low-latency network. 

A region could be made up of just 1 data center or multiple data centers.

**In simple terms, azure region is a group of 1 or more data centers.** ⭐ 

![azure-region](https://github.com/barialim/architecture/blob/master/azure-region.jpg)

You have the flexibility to deploy your applications and data to any Azure region you want. You can even deploy across multiple regions to deliver cross-region resiliency.

Azure is generally available in 60+ regions around the world, and it's still growing.

### Cross-region Resiliency
In general, resilience is the ability of a software to react to problems in one of its components and still provide the best possible service. Both your software and the underlying infrastructure must be resilient. If there is a problem, the end user should not know about it. The request must be handled and processed by another region. The end user should get the same level of service. We can get this resiliency, by deploying our application and data in at least 2 regions. In this example we have our application and data deployed in two regions - `Region A and Region B`. 

![azure-resiliency](https://github.com/barialim/architecture/blob/master/azure-cross-region-resiliency.jpg)

If there is a region level failure, for example, let's say `Region A` has gone down. The Azure Traffic Manager is smart enough to send all the requests to `Region B`. The end user gets the same response. He does not even know there is a region level failure. When Region A is back online, the Azure Traffic Manager will distribute the traffic between both the regions again.




## Region Pairs

## Availability Set 


## Availability Zone 
Azure Availability Zone (AZ) is a unique physical location within an Azure region. Each AZ is made up of one or more datacenters with independent power, cooling, and networking. AZ is also known as Data center within Azure Region.

AZ is an `Infrastructure` level HA offering that protects your application/data services from Data center failure. ⭐
 
> ⚠️Note: Not all Regions have Availability Zones. Make sure you check whether 

Regions that support AZ have a minimum of `three separate zones` to ensure resiliency. ⭐ 

![availability-zone](https://github.com/barialim/architecture/blob/master/azure-availability-zones.jpg)

**Zone-redundant** services replicate your applications and data across Azure Zones to protect from single-points-of-failure.

With AZs, Azure offers industry best `99.99%` VM uptime **SLA(Service Level Agreement)**

## 

https://k21academy.com/microsoft-azure/az-104/az-104-region-availability-zone-availability-sets-and-fault-domainupdate-domain-in-microsoft-azure/

## Availability options for Azure Virtual Machines
https://docs.microsoft.com/en-us/azure/virtual-machines/availability

## Terminology
* ****