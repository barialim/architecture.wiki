# Table of Content
- [Overview](#overview)
- [Databases](#database)
  * [Azure database for PostgreSQL](#azure-database-for-postgresql)
  * [Direct connection to DB vs pulling data through REST API](#direct-connection-to-db-vs-pulling-data-through-rest-api)
    - [Problem with Stored Procedures](#problem-with-stored-procedures)  
    - [Advantages of NOT implementing business logic in Stored Procedure](#advantages-of-not-implementing-business-logic-in-stored-procedure)
    - [Disadvantages of implementing business logic in REST API backend layer](#disadvantages-of-implementing-business-logic-in-rest-api-backend-layer)
  * [Database Sharding](#Database-Sharding)
- [Data Caching](#data-caching)
  * [Time to Live or TTL](#Time-to-Live-or-TTL)
  * [Azure cache for Redis](#azure-cache-for-redis)
    - [Available HA options in various tiers](#Available-HA-options-in-various-tiers)
    - [Data Persistence and Supported Data Types](#Data-Persistence-and-Supported-Data-Types)
    - [Features](#Features)
    - [Geo-replication DR or HA](#Geo-replication-DR-or-HA)
    - [Cache Refresh](#Cache-Refresh)
    - [Security](#security)
    - [Connect privately to cache](#Connect-privately-to-cache)
    - [Encryption](#Encryption)
      * [In Transit](#in-Transit)
      * [At Rest](#at-Rest)
      * [Customer Managed Key](#Customer-Managed-Key)
      * [On Persistence](#on-Persistence)
      * [Conclusion](#Conclusion)
- [Analytics & Big Data Platform](#analytics-and-big-data-platform)
- [Terminology](#terminology)

## Overview

## Databases 
### Azure database for PostgreSQL

### Direct connection to DB vs pulling data through REST API

When it comes to large applications with large database with millions of records, you'll quickly come to realize that plain CRUD statements are simply not a best practice to have in your code to implement complex logic.  

So you start thinking other alternatives like creating Stored Procedures and Triggers in a dedicated file to implement complex logic with multiple condition blocks. After sometime you'll realize that that even this is an anti-pattern when it comes to your application talking to a database. Although you improved your approach to what you had, but this considered to be a cumbersome pattern. Database offers great performance through its built-in caching functionality when performing CRUD operations, but long Stored Procedures is considered to be anti-pattern. 

#### Problem with Stored Procedures
- **Difficult to manage & migrate Stored Procedures to different DB**
  
  Now imagine you want to switch DB which does not support the concept of Store procedure. What will you do now? 

  You're forced to move the procedures to your code-base instead, where you can be pretty sure that once you program it lets say in Java, it'll always stay there no matter which database engine you use. Not to mention, your procedures are usually part of your business logic and it is not a good idea to have your business logic splatered across your codebase and database.

  Logic implemented in programing language like Java ORM framework is known to be DB technology agnostic. 

  Ideally, you should always have a mediator between the database and the client implementing its own business rules. Providing direct access to database is not a good idea, because when you do so, the one with access has direct access to the tables and can do pretty much anything with the data there is.

#### Advantages of NOT implementing business logic in Stored Procedure
- **Migrating to other platforms is easier**: Migrating to a new database engine? Definitely. Migrating the whole mediator to a new language? Not really.
- **The Business Logic is also needed when calling directly the database. It won't take much longer to develop**: As explained previously, the procedures problem.
- **Security**: With proper authorization having mediator is definitely much more secure than giving a user direct access to the database, because you restrict him to the end points which run only the queries you want to.
- **Maintainability**: One of the best benefits of having a mediator. If there is a bug in an API your clients call, you fix it, push the fix to your VCS repository, build your mediator from the correct version of VCS containing the fix and all your clients are suddenly using the fix, without them needing to download an update. This is simply impossible to do, if the queries are stored directly in the client applications. In that case, clients are forced to update their application.

#### Disadvantages of implementing business logic in REST API backend layer
- **Takes longer to develop**: Of course, you are creating a new system, that is going to be more time consuming than simply giving the client a database connection string and let him write the queries.
- **More complex**: Complexity of a system > complexity of a database query.
The server does more work: Not necessarily. With good design, caching,... you can move the load from the database server to the one of the mediator.
- **Slower**: In terms of development? Yes. In terms of speed when retrieving data? No. You can optimize your mediator using caches (such as - popular as of January 2016 - Redis, Elasticsearch) and actually make it deliver data faster than a plain database query.

### Database Sharding
https://www.digitalocean.com/community/tutorials/understanding-database-sharding
    
## Data Caching
Caching is a mechanism to store frequently accessed data in a data store temporarily and retrieve this data for subsequent requests instead of extracting it from the original data source. ⭐ 

This process improves the performance and availability of an application.

Reading data from the database may be slower if it needs to execute complex queries. ⭐ 
### Time to Live or TTL
Time to live (TTL) is the time that an object is stored in a caching system before it’s deleted or refreshed.

### Azure cache for Redis
- ACFR is a high-performance fully managed in-memory data caching technology for faster retrieval of data that comes with built-in HA.
- This ensures low-latency, high throughput by reducing the need to perform slow I/O operations. 
- The goal of HA architecture is to ensure that your managed Redis instance is functioning even when its VMs are impacted by planned or unplanned outages.

Redis cache implements HA using multiple VMs called "**_Nodes_**" for cache. It configures these nodes such that data replication and failover happens in coordinated manners. It also orchestrates maintenance operations such as Redis software patching. 

#### Available HA options in various tiers 

- **HA options**
  - Standard Replication
    * Azure Redis cache in the Standard/Premium tier runs on a pair (two) of Redis servers by default. The "**two**" servers are hosted on dedicated VMs.
    * Open-source Redis _**allows only one server to handle data write**_ requests. This server is the **primary node**, while the other **replica**.
    * After it provisions the server nodes, _Azure Cache for Redis assigns primary and replica roles to them_. 
    * **Primary Node**: is responsible for servicing write as well as read requests from Redis clients. On a write operation, it commits a new key and a key update to its internal memory and replies immediately to the client.
    * **Replica Node**: It forwards the operation to the replica asynchronously.
    * **Redundancy and Resiliency**: If the primary node in a Redis cache is unavailable, the replica will promote itself to become the new primary automatically. ⭐ This process is called a failover. The replica will wait for sufficiently long time before taking over in case that the primary node recovers quickly. When a failover happens, Azure Cache for Redis provisions a new VM and joins it to the cache as the replica node. The replica performs a full data synchronization with the primary so that it has another copy of the cache data. [Failover and patching for Azure Cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-failover).
    * **Additional/Multi-Replica Nodes**: Azure Cache for Redis allows additional replica nodes in the Premium tier. A multi-replica cache can be configured with up to three replica nodes. Having more replicas generally improves resiliency because of the additional nodes backing up the primary. Even with more replicas, an Azure Cache for Redis instance still can be severely impacted by a datacenter- or AZ-wide outage. You can increase cache availability by using multiple replicas in conjunction with **zone redundancy**.
       
      ![standard replica](https://github.com/barialim/architecture/blob/master/azure-redis-strandard-replication.png)
      >  ⚠️**Note**: Normally, a Redis client communicates with the primary node in a Redis cache for all read and write requests. Certain Redis clients can be configured to read from the replica node.  
  - Zone Redundancy
    * Azure Redis cache supports Zone redundant configurations in Premium & Enterprise tiers. A [zone redundant cache](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-zone-redundancy) can place its nodes across different [Azure Availability Zone (AZ) /Data center](https://docs.microsoft.com/en-us/azure/availability-zones/az-overview) in the same region. It eliminates datacenter or AZ outage as a single point of failure and increases the overall availability of your cache.  

    * **Premium tier**: The following diagram illustrates the zone redundant configuration for the Premium tier:
      ![zone redundant configuration](https://github.com/barialim/architecture/blob/master/zone-redundancy-ha.png)
    * **Distributed nodes in a Zone redundant cache**: Azure Cache for Redis distributes nodes in a zone redundant cache in a **round-robin manner** over the AZs you've selected. It also determines which node will serve as the primary initially.
    * **Redundancy & Resiliency**: A zone redundant cache provides automatic failover. When the current primary node is unavailable, one of the replicas will take over. Your application may experience **_higher cache response time_** if the new primary node is located in a different AZ.
      * **Azure Availability Zone (AZs)**: AZs are geographically separated. Switching from one AZ to another alters the physical distance between where your application and cache are hosted. This change impacts **"round-trip"** network latencies from your application to the cache. The extra latency is expected to fall within an acceptable range for most applications. We recommend that you test your application to ensure that it can perform well with a zone-redundant cache. When a failover happens, Azure Cache for Redis provisions a new VM and joins it to the cache as the replica node. The replica performs a full data synchronization with the primary so that it has another copy of the cache data.

    * **Benefits**
      * Azure cache for Redis under Premium tier gives you high-performance, and throughput, low latency, better availability and more feature. 
      * Premium caches are deployed on more powerful VMs compared to those under Basic/Standard tier.  
 
  - **Geo-replication**
    * Geo-replication is a mechanism for linking two or more Azure cache for Redis instances, typically spanning two Azure regions. 
    > ⚠️ Note: Geo-replication in the Premium tier is designed mainly for DR. 
    * Geo-replication is supported in Premium pricing tier. 
    * Both Primary and Secondary instances needs to be in the same pricing tier
    * If Primary node in becomes unavailable for any reason (most likely due to planned maintenance), the replica will promote itself to become the new Primary automatically. This process is called **failover**. The replica will wait for sufficiently long time before taking over in case that the primary node recovers quickly.
    * It also can stop working because of unplanned events such as failures in underlying hardware, software, or network.
    * An Azure Cache for Redis will go through many failovers during its lifetime. The high availability architecture is designed to make these changes inside a cache as transparent to its clients as possible.⭐ 
    * Data transfer between the two cache instances is secured by TLS.

    - **"Multi-replica"** Option
      * In addition, Azure Cache for Redis allows additional replica nodes in the Premium tier. A [multi-replica cache](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-multi-replicas) **can be configured with up to three replica nodes**. Having more replicas generally improves resiliency because of the additional nodes backing up the primary. Even with more replicas, an Azure Cache for Redis instance still can be severely impacted by a datacenter- or AZ-level outage. You can increase cache availability by using multiple replicas in conjunction with zone redundancy (**_see above_**). ⭐ 
     
    - **Limitations**
      * Charges egress costs when data is replicated
   
    - **Caveats**
      * Both caches needs to be in the same subscription. 
      * Persistence isn't supported with geo-replication.
      * Scaling down your cache from a Premium to Basic/Standard pricing tier is NOT supported.  
        * Scaling up from Basic to Premium is not supported. First scale up to Standard, then premium. 
      * When a Basic cache is scaled to a new size, all data is lost and the cache is unavailable during the scaling operation.
        * You can't scale from a larger size down to the C0 (250 MB) size. 
      * When a Basic cache is scaled to a Standard cache, the data in the cache is typically preserved.
      * While Standard and Premium caches have a 99.9% SLA for availability, there is no SLA for data loss.
    
#### Pricing Tiers
Azure Redis Cache has three pricing layers with different features, performance, and budget.
- **Standard**: this tier offers an SLA & provides a replicated cache. The data automatically replicated between the two nodes - ideal for prod-level apps.
- **Premium**: provides better performance, bigger workloads, enhanced security, and DR; Backups and snapshots can be created, and restored in-case of failures. It also offers cache persistence which persists data stored inside in-memory cache. It also provides a cluster, which automatically shares data across multiple nodes. Hence, this allows creating workloads of bigger memory sizes, and get better performance.  
- **Enterprise**:  

#### Supported Data Types
Azure cache for Redis supports various formats. It supports data structures like Strings, Lists, Sets, and Hashes. For more on [data types](https://www.red-gate.com/simple-talk/dotnet/net-development/overview-of-azure-cache-for-redis/).

#### Features
Azure Cache for Redis has many features for management, performance, and high availability. Here are a few of the most important:
- **Fully Managed**e: ACFR is a fully managed version of an open-source Redis server. i.e., it monitors, manages, hosting, and secure the service by default.
- **High Performance**: ACFR enables an application to be responsive even the user load increases. It does so by leveraging the low latency, high-throughput capabilities of the Redis engine.
- **Geo-replication**: ACFR allows replicating or syncing the cache in multiple regions in the world. One cache is primary, and other caches act as secondaries. The primary cache has read and write capabilities, but the secondary caches are read-only. If the primary goes down, then one secondary cache becomes primary. The significant advantage of this is high availability and reliability.
- **Cache Cluster**: The cluster automatically shards the data in the cache across multiple Azure Cache for Redis nodes. A cluster increases performance and availability. Each shard node is made of two instances. When one instance goes down, the application still works because other instances in the cluster are running.

#### Geo-replication DR or HA

https://www.ais.com/azure-redis-cache-geo-replication-dr-or-ha/

#### Cache Refresh
In most cases, data held in cache is copy of data that's held in the original data store. 

The data in the original data store might change after it was cached, causing the cached data to become stale (no longer fresh/up-to-date).

Many caching systems enables you to configure the cache to expire data and reduce the period for which data may be out of date, and Redis cache offers this through setting an expiration on the data or through various [eviction policies](https://docs.microsoft.com/en-us/rest/api/redis/redisenterprisecache/databases/get#evictionpolicy) (default is VolatileLRU) to trigger updates in order to avoid data becoming stale. see [Memory management](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-best-practices#memory-management) for more information. 

> ⚠️ Note: Consider the expiration period for the cache and the objects that it contains carefully. If you make it too short, objects will expire too quickly and you will reduce the benefits of using the cache. If you make the period too long, you risk the data becoming stale.

#### Security
- Securing Azure cache for Redis with VNet [more on Network Security](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/security-baseline#network-security) 
  * If you deploy your Azure cache for Redis within a Vnet, it can only be accessible by VMs and apps from within the same VNet.  
    * [How to configure VNet Support for a Premium Azure Cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet)
  * You may also specify firewall rules with a start and end IP address range. When firewall rules are configured, only client connects from the specified IP address ranges can connect to the cache. 
    * [How to configure Azure Cache for Redis firewall rules](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#firewall)  

#### Connect privately to cache
- Does service support private link? 
  * Azure cache for Redis does support [Private Link](https://github.com/barialim/architecture/wiki/Azure-Security#azure-private-link) (`connect privately from VNet to your cache instance offered as PaaS service`) through [Private Endpoint](https://github.com/barialim/architecture/wiki/Azure-Security#azure-private-endpoint).
  * By using Private Link, you can connect to an Azure Cache for Redis instance from your virtual network via a private endpoint, which is assigned a private IP address in a subnet within the virtual network. Once a private endpoint is created, all access to your cache instance will be restricted to only connections using the private IP addresses when public network access is disabled.
- Are there any scenarios where private link cannot be used? 
  * To use private endpoints, your Azure Cache for Redis instance needs to have been created after `July 28th, 2020`.
  * Currently, the following features are **NOT Supported** with Private Endpoint
    - geo-replication
    - firewall rules
    - portal console support
    - multiple endpoints per clustered cache
    - persistence to firewall and VNet injected caches
  * Network Security Group (NSG) is **NOT** enabled for Private Endpoint. see [NSG enabled for Private endpoint](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-private-link#are-network-security-groups-nsg-enabled-for-private-endpoints)
> ℹ️ **Source**: can be found on [Azure Private Link for Azure Cache for Redis in general availability](https://azure.microsoft.com/en-us/updates/azure-private-link-for-azure-cache-for-redis-in-general-availability/)

#### Encryption 
- Security and privacy of data in Azure cache for Redis is an important area of concern for organizations thinking of leveraging this service. 
- Azure in general offers some different ways to encrypt data depending of the services used.
- We will discuss below some of those options in Azure Cache for Redis service.

##### In Transit 
- Does the service support encryption in transit? 
  - Azure cache for Redis supports encryption in transit through SSL/TLS encrypted communication by default. 
  - TLS versions 1.0, 1.1 and 1.2 are currently supported. 
- What are the encryption options? 
  - Azure cache for Redis offers encryption in transit through TLS >= v1.0 by default, and if your client library or tool doesn't support TLS, then enabling unencrypted connections can be done [through the Azure Portal](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#access-ports) or [management APIs](https://docs.microsoft.com/en-us/rest/api/redis/redis/update). In such cases where encrypted connections aren't possible, placing your cache and client application into a virtual network would be recommended. See [secure your cache with a virtual network](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet).
- What are the limitations? 
  - TLS 1.0 and 1.1 are on a path to deprecation industry-wide, so use TLS 1.2 if at all possible. 

- Microsoft gives customers the ability to use Transport Layer Security (TLS) protocol to protect data in transit, when it’s traveling between the cloud services and client applications. Microsoft datacenters negotiate a TLS connection with client systems that connect to Azure services. see [Benefits of TLS](https://github.com/barialim/architecture/wiki/Azure-Security#in-transit)

##### At Rest 
- Does the service support encryption at rest? 
  - On Azure Redis, all data stays in the Virtual Machine memory all the time. 
  - Azure cache for Redis is an in-memory data store. Hence, you shouldn't worry about data at-rest as it is not being persisted by default. Therefore, all data stays in the VM memory all the time, and its impossible to obtain physical access to this fully-managed VM and compromise this data, unless you decide to persist your data outside this VM, where encryption at rest can be enabled only under "**Premium**" pricing tier through Azure Storage. 
- What are the encryption options? 
  - Encryption at rest comes into picture if data is persisted, and not when data is stored in-memory on fully managed VM. Hence, Azure cache for Redis "**only**" supports encryption at rest when data is persisted under "Premium" pricing tier. 
  - More on [configuring data persistence in Azure cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-persistence#what-is-data-persistence) under "**Premium**" pricing tier.  
- Why is it that data stored in-memory on VM cannot be compromised? 
  - Any attempt to encrypt Redis data and using encrypt/decrypt hashes on server-side will use the VM memory at the same way, having the same exposure. For that reason, **Redis encryption at rest is not implemented and not supported**. 
  - In any case, only the Redis process assigned to some memory segments can access it, maintaining all data private without any possibility to externally access it. Is the operating system that guarantees that. 
  - Each process on Windows has a virtual address space and all threads of a process can access its virtual address space. However, threads cannot access memory that belongs to another process, which protects a process from being corrupted or data read by another process.
- What are the limitations (e.g. cannot encrypt metadata in a control plane, etc.)? 
  - N/A
> ⚠️ Note 
> Azure Storage automatically encrypts data when it is persisted. You can use your own keys for the encryption. For more information, see [Customer-managed keys with Azure Key Vault](https://docs.microsoft.com/en-us/azure/storage/common/storage-service-encryption).
- Other tiers
  - On **Standard C1** and _above_ tiers (Premium tier included) each Redis node runs on a dedicated Virtual Machine.
  - On **Standard C0** and _below_ (Basic tier included), the Redis instances remains in a shared environment and the same Virtual Machine is used by more than one Redis instance. 

##### Customer Managed Key
- Does the service support encryption with customer managed key?
  - **Background**: Data in a new storage account is encrypted with MSFT-managed keys by default. You can continue to rely on MSFT managed-keys for encryption at rest **if you decided to "Persist" your data** through Azure cache for Redis with their "Premium" pricing tier, or you can manage encryption with your own keys. 

  - Hence, if you decided to choose to manage encryption with your own keys, **you've two options**.  
    - You can specify a _customer-managed_ key to use for encrypting and decrypting data in Blob storage and in Azure Files.1,2 Customer-managed keys must be stored in Azure Key Vault or Azure Key Vault Managed Hardware Security Model (HSM) (preview). For more information about customer-managed keys, see [Use customer-managed keys for Azure Storage encryption](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview).
    - You can specify a _customer-provided_ key on Blob storage operations. A client making a read or write request against Blob storage can include an encryption key on the request for granular control over how blob data is encrypted and decrypted. For more information about customer-provided keys, see [Provide an encryption key on a request to Blob storage](https://docs.microsoft.com/en-us/azure/storage/blobs/encryption-customer-provided-keys).
- What are the limitations of using customer managed key? 
  - Customer would have to take the responsibility of keys storage (Azure Key Vault or Key Vault HSM), rotations, and controls.     
  - Both _customer-provided/ and managed_ keys option supports limited Azure storage types (Blob and File or just Blob), whereas, MSFT managed-keys supports all types (Blob, File, Queue, and Table). See [comparison table](https://docs.microsoft.com/en-us/azure/storage/common/storage-service-encryption?toc=/azure/storage/blobs/toc.json#about-encryption-key-management) for more information.  

##### On Persistence
- Azure Cache for Redis offers Redis persistence using either RDB (Redis Database) persistence or AOF (Append Only File) persistence models. For more, see [Redis persistence options](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-persistence).
- Azure cache for Redis writes the data into Azure Storage account that you own and manage, and Azure Storage automatically encrypts data when it is persisted. ⭐ More on [Azure Storage encryption for data at rest](#At-rest)
- Redis Persistence function **"is only supported in Premium tier"** in order to persist data stored in Redis. 
- You can also take snapshots and back up the data, which you can load in case of a hardware failure. 
> ⚠️ Note
> Because these data will be saved externally this needs some special attention related to data security and encryption. ⭐ 

##### Conclusion 
- Despite Azure have some different ways to encrypt and secure data, for Azure cache for Redis service, encryption in-transit using SSL/TLS 1.2 is the recommended way. 
- Encryption at-rest is not needed as the Virtual Machine that hosts the Redis node already guarantees the security and privacy of data in-memory, and Redis Persistence is guaranteed by Azure Storage encryption.
- Any encryption on client-side is seen as CPU intensive and add more time to process, hence, losing the advantage of having a quick Cache service with very low-latency. ⭐    

## Big Data Analytics Platform

**Big data** is an extremely large volume of data and datasets that come in diverse forms and from multiple sources. 

Many organizations have recognize the advantage of collecting as much as data as possible, but its not enough just to collect and store big data, you've to put it to use. Thanks to evolution of technology, organizations can use big data analytics to transform TBs of data into actionable insight. 

### What is Big data Analytics
Big data analytics describes the process of uncovering trends, patterns, and correlations (connection/relationship between two+ things) in large amounts of raw data to help make data-informed decisions.

With the explosion of data, early innovation projects like **Hadoop**, **Spark**, and **NoSQL** databases were created for the storage and processing of big data. Recently, big data analytics methods are being used with emerging technologies, like machine learning, to discover and scale more complex insights.

### When is data Big data? 
There is no official definition. What one person considers big data may just be a traditional dataset in another person's eyes. 

That doesn't mean that people don't offer up various definitions for it **for example,** some would define it as any type of data that is distributed across multiple systems. 

In some respects, that’s a good definition. Distributed systems tend to produce much more information than localized ones because distributed systems involve more machines, more services, and more applications, all of which generate more logs containing more information.

On the other hand, you can have a distributed system that doesn’t involve much. For instance, if you mount your laptop’s 500-gigabyte hard disk over the network so that you can share it with other computers in your house, you would technically be creating a distributed data environment. But most people wouldn’t consider this an example of big data.

### How big data analytics work

### Databricks 

#### Databricks Use Case?

### Cloudera Data Platform

#### CDP Data Warehouse 

#### CDP Data Hub

- **Impala**:
- **Perquet**: 

## Terminology
- **Geo-replication**: is a type of data storage replication where the same data is stored on a server in multiple distinct physical locations. 
  ![geo-replication](https://github.com/barialim/architecture/blob/master/geo-replication.png) 
- **Multi-model database**:
- **Geo-distributed database**: 
-  