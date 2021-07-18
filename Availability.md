## High availability
- Is the service highly available? 
  
  Yes, by default, caches in the standard or premium tier have built-in replication with a two-node configuration—a primary and a replica hosting two identical copies of your data.

- How does the high availability work?
 
  A high availability architecture ensure your managed Redis instance is functioning even when outages affect the underlying virtual machines (VMs), both planned and unplanned outages.

  Azure Cache for Redis implements high availability by using multiple VMs, called **nodes**, for a cache. The nodes are configured such that data replication and failover happen in coordinated manners. In a Basic cache, the single node is always a primary. In a Standard or Premium cache, there are two nodes: one is chosen as the primary and the other is the replica.

  High availability also aids in maintenance operations such as Redis software patching. See official documentation for various [HA options](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-high-availability).

  ⚠️ NOTE:  A Basic cache doesn't have multiple nodes and doesn't offer a service-level agreement (SLA) for its availability. Use a Standard or Premium cache for a multi-node deployment, to increase availability.

  New in preview, Azure Cache for Redis can now support up to four nodes in a cache distributed across multiple availability zones. This update can significantly enhance the availability of your Azure Cache for Redis instance, giving you greater peace of mind and hardening your data architecture against unexpected disruption.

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

  In the case where you cache instances across the glob, Azure offers linked cache (Once linked together, one instance is named the primary linked cache and the other the secondary linked cache) instances through Geo-replication HA with __user controlled failover__. 

  ⚠️ NOTE: Geo-replication doesn't provide automatic failover because of concern over added network roundtrip time between regions if the rest of your application remains in the primary region. 🥇  You'll need to manage and start the failover by unlinking the secondary cache. Unlinking promotes it to be the new primary instance. See [Enterprise tiers]() for more advanced form of geo-replication. 

- Can service be recovered if both paired regions are unavailable? 

  Yes absolutely, if both the regions are down, azure prioritizes to recover at least one region from the pair, so we have our apps and data available again soon. If applications are deployed across regions that are not paired, recovery might be delayed, in the worst case the chosen regions may be the last two to be recovered. For more information, see [Azure resiliency technical guidance](https://github.com/uglide/azure-content/blob/master/articles/resiliency/resiliency-technical-guidance.md).

- How is service's data/configuration being backed up? 

  Microsoft recommend using the Redis data persistence feature in the Premium tier to increase the resiliency against data loss. The Premium tier allows you to persist the cache data in an Azure Storage account. 

  In a Basic/Standard cache all the data is stored only in memory. 🚩 In case of underlying infrastructure issues there can be potential data loss. We recommend using the [Redis data persistence](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-persistence) feature in the Premium tier to increase resiliency against data loss. Azure Redis Cache offers **Redis Database (RDB)** and **Append Only File (AOF)** options in Redis persistence. For more information, see [How to configure persistence for a Premium Azure Redis Cache](https://github.com/Huachao/azure-content/blob/master/articles/redis-cache/cache-how-to-premium-persistence.md).

  - Learn more about the [advantages and disadvantages of RDB & AOF persistence](https://redis.io/topics/persistence#rdb-advantages).

  ⚠️ NOTE: The SLA does not cover protection from data loss. The SLA only covers connectivity to the Cache endpoints. See SLA section below for more info.

- What are the ranges of RTO/RPO that can be configured? 
- How different DR setups impact service TCO?

  Azure Redis service is fully managed service, and therefore, TCO might have less input   

- Any other limitations to service's DR capabilities? 
  
  - As mentioned above in this section, Geo-replication doesn't provide automatic failover because of concern over added network roundtrip time between regions if the rest of your application remains in the primary region. 🥇 You'll need to manage and start the failover by unlinking the secondary cache. Unlinking promotes it to be the new primary instance. See Enterprise tiers for more advanced form of geo-replication. 
  - Although Geo-replication is designed as a disaster-recovery solution, some features aren't supported with geo-replication:
    
    - Zone Redundancy isn't supported with geo-replication.
    - Persistence isn't supported with geo-replication.
    - Both caches must be in the same subscription.
    - The secondary linked cache is either the same cache size or a larger cache size than the primary linked cache.
    - Both caches are created and in a running state.
    - Clustering is supported if both caches have clustering enabled and have the same number of shards.
    - Caches in the same VNET are supported.
    - Caches in different VNETs are supported with caveats. See [Can I use geo-replication with my caches in a VNET?](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-geo-replication#can-i-use-geo-replication-with-my-caches-in-a-vnet) for more information.

  - Data transfer between Azure regions will be charged at standard [bandwidth rates](https://azure.microsoft.com/pricing/details/bandwidth/). 

## Services SLA
- What's the service's SLA? 
  
  Azure Cache for Redis already offers an industry-standard 99.9 percent service level agreement (SLA). With the addition of zone redundancy, the availability increases to a 99.95 percent level, allowing you to meet your availability needs while keeping your application nimble and scalable.
  
  For any Enterprise and Enterprise Flash tier Cache deployed to three or more Availability Zones in the same Azure region, Azure guarantee that you will have connectivity to the Cache Endpoint at least 99.99% of the time.

  For any Enterprise and Enterprise Flash tier Cache deployed (1) to at least three Azure regions and three or more Availability Zones in each region and (2) with active geo-replication enabled for all Cache instances, we guarantee that you will have connectivity to one regional Cache Endpoint at least 99.999% of the time once the active geo-replication feature becomes generally available (i.e., is not a preview feature).

- Are there any limitations to this SLA (e.g. only in regions with Availability Zones, etc.)
  
  The Basic tier of the Azure Cache for Redis Service is not covered by this SLA.

- Are there any other considerations that have to be taken into account when assessing overall SLA? 

  The SLA only covers connectivity to the Cache endpoints. The SLA does not cover protection from data loss. MSFT recommend using the Redis data persistence feature in the Premium tier to increase resiliency against data loss. 🚩

## General FAQ

For more info, see [Azure Redis Cache FAQ](https://github.com/Huachao/azure-content/blob/master/articles/redis-cache/cache-faq.md) 