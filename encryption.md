
**Encryption at rest**	
- Does the service support encryption at rest? 
  - Azure cache for Redis is an in-memory data store. Hence, you shouldn't worry about data at-rest as it is not being persisted by default. Therefore, all data stays in the VM memory all the time, and its impossible to obtain physical access to this fully-managed VM and compromise this data, unless you decide to persist your data outside this VM, where encryption at rest can be enabled only under "**Premium**" pricing tier through Azure Storage. 
- What are the encryption options? 
  - Encryption at rest comes into picture if data is persisted, and not when data is stored in-memory on fully managed VM. Hence, Azure cache for Redis "**only**" supports encryption at rest when data is persisted under "Premium" pricing tier. 
  - More on [configuring data persistence in Azure cache for Redis](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-persistence#what-is-data-persistence) under "**Premium**" pricing tier.  
- What are the limitations (e.g. cannot encrypt metadata in a control plane, etc.)? 
  - N/A
> ⚠️ Note 
> Azure Storage automatically encrypts data when it is persisted. You can use your own keys for the encryption. For more information, see [Customer-managed keys with Azure Key Vault](https://docs.microsoft.com/en-us/azure/storage/common/storage-service-encryption).

**Encryption in transit**
- Does the service support encryption in transit? 
- What are the encryption options? 
- What are the limitations? 

**Customer Managed Key**
- Does the service support encryption with customer managed key?
- What are the limitations of using customer managed key? 
