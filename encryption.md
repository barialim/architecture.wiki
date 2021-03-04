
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
  - Azure cache for Redis supports encryption in transit through SSL/TLS encrypted communication by default. 
  - TLS versions 1.0, 1.1 and 1.2 are currently supported. 
- What are the encryption options? 
  - Azure cache for Redis offers encryption in transit through TLS >= v1.0 by default, and if your client library or tool doesn't support TLS, then enabling unencrypted connections can be done [through the Azure Portal](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#access-ports) or [management APIs](https://docs.microsoft.com/en-us/rest/api/redis/redis/update). In such cases where encrypted connections aren't possible, placing your cache and client application into a virtual network would be recommended. See [secure your cache with a virtual network](https://docs.microsoft.com/en-us/azure/azure-cache-for-redis/cache-how-to-premium-vnet).
- What are the limitations? 
  - TLS 1.0 and 1.1 are on a path to deprecation industry-wide, so use TLS 1.2 if at all possible. 

**Customer Managed Key**
- Does the service support encryption with customer managed key?
  - **Background**: Data in a new storage account is encrypted with MSFT-managed keys by default. You can continue to rely on MSFT managed-keys for encryption at rest **if you decided to "Persist" your data** through Azure cache for Redis with their "Premium" pricing tier, or you can manage encryption with your own keys. 

  - Hence, if you decided to choose to manage encryption with your own keys, **you've two options**.  
    - You can specify a _customer-managed_ key to use for encrypting and decrypting data in Blob storage and in Azure Files.1,2 Customer-managed keys must be stored in Azure Key Vault or Azure Key Vault Managed Hardware Security Model (HSM) (preview). For more information about customer-managed keys, see [Use customer-managed keys for Azure Storage encryption](https://docs.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview).
    - You can specify a _customer-provided_ key on Blob storage operations. A client making a read or write request against Blob storage can include an encryption key on the request for granular control over how blob data is encrypted and decrypted. For more information about customer-provided keys, see [Provide an encryption key on a request to Blob storage](https://docs.microsoft.com/en-us/azure/storage/blobs/encryption-customer-provided-keys).
- What are the limitations of using customer managed key? 
  - Customer would have to take the responsibility of keys storage (Azure Key Vault or Key Vault HSM), rotations, and controls.     
  - Both _customer-provided/ and managed_ keys option supports limited Azure storage types (Blob and File or just Blob), whereas, MSFT managed-keys supports all types (Blob, File, Queue, and Table). See [comparison table](https://docs.microsoft.com/en-us/azure/storage/common/storage-service-encryption?toc=/azure/storage/blobs/toc.json#about-encryption-key-management) for more information.  