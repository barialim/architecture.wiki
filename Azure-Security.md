### Managed Identity
Manage Identities is a great **feature of Azure AD**. 

A common challenge for developers is the management of secrets and credentials to secure communication between different services. 

Managed Identity can be used to perform secure authenticate to any Cloud service while **maintaining NO Credentials** in your source code. 

On Azure, Managed Identities eliminate the need for developers having to manage credentials by providing an identity for the Azure Resource in Azure AD and using it to obtain Azure AD tokens. 

To better understand Managed Identities, let's understand some classical scenarios on how we would perform AuthN in most Azure Services.

#### Using Keys for AuthN


