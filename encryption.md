
**Encryption at rest**	
- Does the service support encryption at rest? 
  - Redis is an in-memory data store. Hence, you shouldn't worry about security of data at-rest as all data stays in the VM memory all the time, unless you decide to persist your data outside this fully managed VM, which is only offered under "**Premium/Enterprise**" pricing tier. 
  - Azure cache offer persistence using the following models:
    - "**RDB Redis Database**": When RDB is configured, Azure cache for Redis persists a snapshot of the Azure cache for Redis in a Redis binary format to disk based on a configurable backup frequency. If a catastrophic event occurs that disables both the primary and replica cache, the cache is reconstructed using the most recent snapshot.
    - "**AOF Append only File**": When AOF is configured, Azure cache for Redis saves every write operation to a log that is saved at least once per second into an Azure Storage account. If a catastrophic event occurs that disables both the primary and replica cache, the cache is reconstructed using the stored write operations.

- What are the encryption options? 
- What are the limitations (e.g. cannot encrypt metadata in a control plane, etc.)? 

**Encryption in transit**
- Does the service support encryption in transit? 
- What are the encryption options? 
- What are the limitations? 

**Customer Managed Key**
- Does the service support encryption with customer managed key?
- What are the limitations of using customer managed key? 
