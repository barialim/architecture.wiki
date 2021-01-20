### Managed Identity
Manage Identities is a great **feature of Azure AD**. 

A common challenge for developers is the management of secrets and credentials to secure communication between different services. 

Managed Identity can be used to perform secure authentication to any Cloud service while **maintaining NO Credentials** in your source code. 

On Azure, Managed Identities eliminate the need for developers having to manage credentials by providing an identity for the Azure Resource in Azure AD and using it to obtain Azure AD tokens. 

To better understand Managed Identities, let's understand some classical scenarios on how we would perform AuthN in most Azure Services.

#### Using Keys for Service:Service AuthN
![Service:Service AuthN using Keys](https://github.com/barialim/architecture/blob/master/authN-using-keys.png)
1. Two Service communicating with each other; Service A (client) sending key to Service B (server)
2. Service B validating the key; checks permission and authZ this key
3. Returns the result
 
`Fine-graining: permissions`

`Storing: those in your App code`

Pretty simple, but as you can imagine this imposes some challenges (see above **Managing Keys**) and highest security risks. Because usually those keys are usually stored in your service configuration files, and while you can move the keys out of your configuration file into an external service like `Azure Key Vault` which off course you should do, but again that would leave you with a challenge of how you can _securely_ connect to Key Vault without maintaining any keys; any credentials within your source code/configuration file. This brings use to the second case **using Azure AD** for Service:Service AuthN. 

#### Using Azure AD for Service:Service AuthN
![Service:Service AuthN using AAD](https://github.com/barialim/architecture/blob/master/authN-using-AAD.png)

1. Service A sends identity credentials to Azure AD in order to connect to Service B
2. Once those credentials are validated by Azure AD, it returns a **Token**
3. Service A only then sends this token to Service B
4 & 5. Service B, who will then connect to Azure AD to get Open ID configuration
6. Service B will then verify the Token and its AuthN layer 
7. Result is return to Service A

This provide much better security compare to using Keys bcoz Azure AD has bunch of features around security and smart alerting. But we're still left with one more challenge here of storing this **identity credentials** somewhere; and they're either present within App code, configuration file, or on the service itself. So we'll some how need to avoid management of credentials within our service. 

To solve this we can use Azure AD Managed Identity. 

### Azure AD Managed Identity

Key Service Characteristics
- Credentials are moved out of  App code/or service 
- Identity is created and tied with resource (VM) lifecycle, and as soon as we delete this VM, that identity will also be deleted
- As easy as One click in Portal/powershell command to set up with **no additional cost** incurred 
- Manage Identities are Service Principles of special type 
- Finally this was known as **MSI** (Managed Service Identity)

Let's take a previous example of connecting 2 services together using Azure AD Managed Identity

#### Using Managed Identity 
![Service:Service AuthN using AAD Managed Identity](https://github.com/barialim/architecture/blob/master/authN-using-AAD-MI.png)
 






