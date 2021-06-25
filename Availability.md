## High availability
- Is the service highly available? 
  
  Yes, Azure cache for Redis has built-in High-availability.

- How does the high availability work?
 
  A high availability architecture ensure your managed Redis instance is functioning even when outages affect the underlying virtual machines (VMs), both planned and unplanned outages.

  Azure Cache for Redis implements high availability by using multiple VMs, called **nodes**, for a cache. The nodes are configured such that data replication and failover happen in coordinated manners. In a Basic cache, the single node is always a primary. In a Standard or Premium cache, there are two nodes: one is chosen as the primary and the other is the replica.

  High availability also aids in maintenance operations such as Redis software patching. See official documentation for various [HA options](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability).

  ⚠️ NOTE:  A Basic cache doesn't have multiple nodes and doesn't offer a service-level agreement (SLA) for its availability. Use a Standard or Premium cache for a multi-node deployment, to increase availability.

- Is it active-active? Active-passive? Multiple followers? 
    
  Azure cache for Redis generally works in a primary/replica relationship. What this mean is that you've a Primary cache instance allows both Read & Write operations and the replica instance Only allows Read operation. The service ensures that both Primary & Replica instances are in sync. This form of configuration is offered in both [Standard](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability#standard-replication) (_in single region_) & [Premium](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability#premium-tier) (_in multi-regions/[geo-replication](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-geo-replication) (typically spanning across two Azure regions)_) tiers. 

  ⚠️ NOTE: Geo-replication is not available in standard or Basic tiers. 

  Azure also more advance form of geo-replication called [Active Geo-replication](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-active-geo-replication)/multi-master writes with strong eventual consistency configuration through their Enterprise and Enterprise Flash tiers. 

  🏆 Active geo-replication groups two Enterprise Azure Cache for Redis instances into a single cache that spans across Azure regions. Both instances act as the local primaries. An application decides which instance(s) to use for read and write requests.

  ⚠️ NOTE: Enabling active geo-replication in the Enterprise and Enterprise Flash tiers increases availability to up to 99.999%. In addition to paying the standard charges for the primary and the replica cache instances, you will also pay some charges for the [data transfer between regions](https://azure.microsoft.com/en-gb/pricing/details/bandwidth/). 
  
- Does it work within Region only? Cross-regions? 
  
  As explained above, there're various HA options supported in Standard, Premium and Enterprise tiers
  
  **HA Options**
  
  - [Standard Replication](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability#standard-replication) 
  - [Zone-redundancy](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability#zone-redundancy) 
  - [Geo-replication](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability#geo-replication)
  
  In summary, HA is offered within a single and cross-region in Standard or above pricing tiers. 
 
- How service high availability impacts TCO? 
  
- Are there any implications of having/not having Availability Zones in Region? 

  Azure Cache for Redis supports zone redundant configurations in the Premium and Enterprise tiers. A zone redundant cache can place its nodes across different Azure [Availability Zones](https://docs.microsoft.com/en-us/azure/availability-zones/az-overview) (_data centers_) in the same region. 

   Therefore, enabling Zone-redundancy HA option, it eliminates datacenter or Availability Zone outage as a single point of failure and increases the overall availability of your cache.

   On the other-hand, if you decided to not opt for Zone-redundancy HA option, then your service will be impacted by data center outage  resulting in single-point-of-failure (SPOF)   

  > How much does it **cost to replicate** my data across Azure Availability Zones?
  > 
  > ⚠️ NOTE: The data transfer charge is the network egress cost of data moving across the selected Availability Zones. 

- Does functionality of the service decrease when faults occur? 
  
  When a failover occurs when a replica node promotes itself to become a primary node, and the old primary node closes existing connections. See [Explanation of a failover](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-failover#explanation-of-a-failover) or [How does patching occurs](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-failover#how-does-patching-occur)

  ⚠️ NOTE: Nodes are patched one-at-time to prevent data loss. Basic cache will have a data loss. Clustered caches are patched one shared at a time. 

  Multiple caches in the same resource group and region are also patched one at a time. Caches that are in different resource groups or different regions might be patched simultaneously.
  
  Because full data synchronization happens before the process repeats, data loss is unlikely to occur when you use a Standard or Premium cache. You can further guard against data loss by [exporting](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-import-export-data#export) data and enabling [persistence](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-persistence).

  🥇 Whenever a failover occurs, the Standard and Premium caches need to replicate data from one node to the other. This replication causes some load increase in both server memory and CPU. If the cache instance is already heavily loaded, client applications might experience increased latency. In extreme cases, client applications might receive time-out exceptions. To help mitigate the effect of more load, [configure](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#memory-policies) the cache's `maxmemory-reserved` setting. See [affect of failure on client application](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-failover#how-does-a-failover-affect-my-client-application)

  A zone redundant cache provides automatic failover. When the current primary node is unavailable, one of the replicas will take over. Your application may experience higher cache response time if the new primary node is located in a different AZ. AZs are geographically separated. Switching from one AZ to another alters the physical distance between where your application and cache are hosted. This change impacts round-trip network latencies from your application to the cache. The extra latency is expected to fall within an acceptable range for most applications. We recommend you test your application to ensure it does well with a zone-redundant cache.

## Disaster recovery
- How service can be recovered in case of region failure? 

  Azure cache for Redis provides built-in HA.

  A zone redundant cache provides automatic failover. When the current primary node is unavailable, one of the replicas will take over. 

  In the case where you cache instances across the glob, Azure offers linked cache (Once linked together, one instance is named the primary linked cache and the other the secondary linked cache) instances through Geo-replication HA with user controlled failover. 

  ⚠️ NOTE: Geo-replication doesn't provide automatic failover because of concern over added network roundtrip time between regions if the rest of your application remains in the primary region. 🥇  You'll need to manage and start the failover by unlinking the secondary cache. Unlinking promotes it to be the new primary instance. See [Enterprise tiers]() for more advanced form of geo-replication. 

- Can service be recovered if both paired regions are unavailable? 
- How is service's data/configuration being backed up? 
- What are the ranges of RTO/RPO that can be configured? 
- How different DR setups impact service TCO?
- Any other limitations to service's DR capabilities?  

## Services SLA
- What's the service's SLA? 
- Are there any limitations to this SLA (e.g. only in regions with Availability Zones, etc.)
- Are there any other considerations that have to be taken into account when assessing overall SLA? 