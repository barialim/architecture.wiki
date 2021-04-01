- Does service support private link? 
  * Azure cache for Redis does support [Private Link]() (`connect privately from VNet to your cache instance offered as PaaS service`) through [Private Endpoint]().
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