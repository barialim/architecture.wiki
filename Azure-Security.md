# Table of Content
- [Hybrid Identity](#hybrid-identity)

- [Managed Identity](#managed-identity)
  * [Using Keys for Service:Service AuthN](#using-keys-for-service-service-authn)
  * [Using Azure AD for Service:Service AuthN](#using-azure-ad-for-service-service-authn)
  - [Using Azure AD Managed Identity](#using-azure-ad-managed-identity)
    * [Key Service Characteristics](#key-service-characteristics)
    * [Managed Identity Endpoint](#managed-identity-endpoint)
    * [Service Support by Managed Identity](#service-support-by-managed-identity)
    * [Type of Managed Identity](#type-of-managed-identity)
    * [When do I use Managed Identities](#when-do-i-use-managed-identities)
  - [Alternative AuthN services](#alternative-authn-services)
    * [Service Principal](#service-principal)
- [Encryption](#encryption)
  * [End to End Encryption (E2EE)](#end-to-end-encryption)
  * [At REST](#at-rest)
  * [In Transit](#in-transit)
  * [Customer Managed Keys](#customer-managed-keys)
- [Terminology](#terminology)

## Network Security Group

## Azure Private Link
Private Link allows you to access your PaaS services over a Private Endpoint. This Private endpoint is deployed into your Virtual Network.
In short, Private Link provides private connectivity from your Virtual Network to Azure PaaS services, whi. 

[![Watch the video](https://i.imgur.com/vKb2F1B.png)](https://www.youtube.com/watch?v=vVDql7IKneg)

Private Link carries traffic privately, which reduces your exposure to threats and helps you meet compliance standards.

In short, Azure Private Link connects your PaaS service such as SQL Server, Storage account or App Service to your subnet and gets a private IP for it. It uses resource called private endpoint to accomplish it. Then you need some DNS-configurations and everything works like a magic.

`My Subnet <---> Private Link <---> PaaS service`
 
Private link is made up of "**three** components:
1. **Private Endpoint** 
2. **Private Link Service** 
3. **Private Endpoint DNS Integration**

Again let's first have a look at the diagram which Microsoft's documentation provides.

![Private endpoint](https://github.com/barialim/architecture/blob/master/private-endpoint.png) 

> Left Side of above image 
- Is Consumer side with several VMs, some of them residing in **Spoke** networks (US East & US West), and one VM resides in **Hub** network. 

### Private Endpoint
Azure Private Endpoint act as a VNet interface that connects you privately and securely to a service powered by Azure "_**Private Link**_".

Private Endpoint uses a private IP address from your VNet, effectively bringing the service into your VNet. The service could be an Azure service such as Azure Storage, Azure Cosmos DB, SQL, etc. or your own [Private Link Service](#private-link-service).

#### Can I use Private endpoint with Azure firewall
**No**, this is a current limitation of private endpoints. The private endpoint will not work properly if firewall rules are configured on the cache.

### Private Endpoint DNS Integration
Now you don't want to mess around with IPs, you'd like to use DNS names. This is where the `Private Endpoint DNS Integration` component comes into play. It allows the registration of the private IP within a `private DNS zone` which is optional, but recommended.


### Private Link Service
Azure Private Link service is the reference to your own service that is powered by [Azure Private Link](private-link). 

![consumer provider endpoint](https://github.com/barialim/architecture/blob/master/consumer-provider-endpoint_LI.jpg)

**Your service** that is running behind Azure Standard Load Balancer can be enabled for **Private Link** access so that consumers to your service can access it privately from their own VNets. 

**Your customers** can create a **private endpoint** inside their VNet and map it to this service. This article explains concepts related to the service provider side.

#### Workflow 
![Private ](https://github.com/barialim/architecture/blob/master/private-link-paas-workflow.png)

## Hybrid Identity

## Managed Identity
Manage Identities is a great **feature of Azure AD**. Make sure you review the [availability status](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/services-support-managed-identities) of managed identities for your resource/service and [known issues](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/known-issues) before you begin.

Managed Identity is tied to an Azure Resource and _**is Not User specific**_. 

A common challenge for developers is the management of secrets and credentials to secure communication between different services. 

Managed Identity can be used to perform secure authentication to any Cloud service while **maintaining NO Credentials** in your source code. 

On Azure, Managed Identities eliminate the need for developers having to manage credentials **_by providing an identity for the Azure Resource in Azure AD_** and using it to obtain Azure AD tokens. 

To better understand Managed Identities, let's understand some classical scenarios on how we would perform AuthN in most Azure Services.

### Using Keys for Service:Service AuthN
![Service:Service AuthN using Keys](https://github.com/barialim/architecture/blob/master/authN-using-keys.png)
1. Two Service communicating with each other; Service A (client) sending key to Service B (server)
2. Service B validating the key; checks permission and authZ this key
3. Returns the result
 
`Fine-graining: permissions`

`Storing: those in your App code`

Pretty simple, but as you can imagine this imposes some challenges (see above **Managing Keys**) and highest security risks. Because usually those keys are stored in your service configuration files, and while you can move the keys out of your configuration file into an external service like `Azure Key Vault` which off course you should do, but again that would leave you with a challenge of how you can _securely_ connect to Key Vault without maintaining any keys; any credentials within your source code/configuration file. This brings use to the second case **using Azure AD** for Service:Service AuthN. 

### Using Azure AD for Service:Service AuthN
![Service:Service AuthN using AAD](https://github.com/barialim/architecture/blob/master/authN-using-AAD.png)

1. Service A sends identity credentials to Azure AD in order to connect to Service B
2. Once those credentials are validated by Azure AD, it returns a **Token**
3. Service A only then sends this token to Service B
4 & 5. Service B, who will then connect to Azure AD to get Open ID configuration
6. Service B will then verify the Token and its AuthN layer 
7. Result is return to Service A

This provide much better security compare to using Keys bcoz Azure AD has bunch of features around security and smart alerting. But we're still left with one more challenge here of storing this **identity credentials** somewhere; and they're either present within App code, configuration file, or on the service itself. So we'll some how need to avoid management of credentials within our service. 

To solve this we can use Azure AD Managed Identity. 

### Using Azure AD Managed Identity 

#### Key Service Characteristics
- Credentials are moved out of  App code/or service 
- Identity is created and tied with resource (VM) lifecycle, and as soon as we delete this VM, that identity will also be deleted
- As easy as One click in Portal or single command in powershell to set up with **no additional cost** incurred 
- Manage Identities are Service Principles of special type 
- Finally this was known as **MSI** (Managed Service Identity)

Let's take the previous example of connecting 2 services together using Azure AD Managed Identity this time

![Service:Service AuthN using AAD Managed Identity](https://github.com/barialim/architecture/blob/master/authN-using-AAD-MI.png)

This time we'll have an Application (`replace Service A`) on a Azure VM connecting to a Key Vault (`replace Service B`) service. 

In this case, the application will still continue to grab a token from Azure AD. When you enable _Managed Identity_, a locally running internal endpoint will be registered (**_Managed Identity Endpoint_**). 

#### Managed Identity Endpoint
MI Endpoint is a small web service running on that VM that is only accessible from within that VM. So only your locally running code can access this web service to request token from it`

1. Your application (service) sends a request to this Endpoint to request a token from it with **NO Credentials** to this endpoint  
2. MI Endpoint service will use internally stored credentials on that VM to connect to Azure AD to grab a token from it
3. AD returns the token to MI Endpoint service 
4. MI Endpoint will then pass the token to your Application 
5. Application makes a request to Key Vault service along with a token 
6 & 7. Key Vault service will then validate this token against Azure AD
8. In the case of Key Vault, additional Token verification is done like **_Access Policy Verification_** are done
9. Once everything is `OK`, a **_Secret_** or anything you've requested will be returned to Application

As you can imagine we can imagine we've solved the issue as in our Code we've **NO Credentials** anywhere, because that request our Application send to MI Endpoint has NO credentials in it. 

Additionally one thing to note that, when you register a Managed Identity; the name of that identity will be the same as that service/resource in Azure. So in the case of this Azure VM, the name of Managed Identity will be the same as your VM name. 

Last but least, the Managed Identity life-cycle is tied to the resource (in this case VM). So if you're going to delete this VM, the identity & service Principal (Object ID) with Azure AD will also be deleted. 

#### Service Support by Managed Identity
When exactly to Use it? 

- Virtual Machines 
- App Service 
- API Management 
- Container Instances  
- Container Registry Task 
- Event Hubs 
- Functions 
- Service Bus
- K8s 
- Logic Apps 
- Data Factory 
- [More...](https://docs.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/services-support-managed-identities)

#### Type of Managed Identity
They are the same in the way they work.

The **only difference** is that if you enable _**System-Assigned Managed**_ Identity for an Azure resource, the Managed Identity gets _automatically created and assigned to that Azure resource_, and will also get deleted when you delete the resource.

**User-Assigned** Managed Identity is created manually and likewise manually assigned to an Azure resource. The lifecycle of a User-Assigned Managed Identity _**is NOT tied **_to the lifecycle of the Azure resource to which it is assigned. 

That means it the Azure resource gets deleted, the User-Assigned Managed Identity will not be deleted from Azure.

#### When do I use Managed Identities
![When can I use Managed Identities](https://github.com/barialim/architecture/blob/master/azure-managed-identities-examples.png)

### Alternative AuthN services
There are alternative Authentication services to access Azure resources. Here're some of those: 
1. Service Principal

2. Shared Signature

3. Account Key/ Access Key / Master Key 

`Note: For most of the scenarios, above is the order of precedence. In some cases Service Principal takes precedence, for scenarios like for the same Azure resource we need to give different permission for different users. Because Managed Identity will be tied to resource, can’t control in the way of user specific.`

#### Service Principal 
Managed Identity manages the creation & automatic renewal of a service principal on your behalf. 

## Encryption 
Encryption is a method by which a plaintext or any time of data is encoded. The encoded data can only be decoded by the person who has the decryption key.

`The encrypted data is referred to as the cipher text, while unencrypted data is called plain text.` 

Data can be compromised both in-transit and at-rest and this data requires protection in both cases.

Hence, encryption plays a major role in protecting data, and there are various different approaches to protect this data both in-transit and at-rest. 

As mentioned above, one of the most effective data protection methods for both data in-transit and data at rest is data encryption.

### In Transit 
In transit data is when it's moving from one system to another system.

>`System = Application, browsers, web connections, or database`

Is also known as, encryption in flight. 

For protecting data in transit, organizations often choose to encrypt sensitive data prior to moving and/or use encrypted connections (HTTPS, SSL/TLS, FTPS, etc.) to protect the contents of data in transit.

* **Benefits of TLS:** TLS provides strong authentication, message privacy, and integrity (enabling detection of message tempering, interception, and forgery), ineroperability, algorithm flexibility, and ease of deployment. 

Please see more about [Azure encryption overview](https://docs.microsoft.com/en-us/azure/security/fundamentals/encryption-overview).

### At Rest
At Rest data is data that is not being accessed and is stored encrypted on a physical/logical medium such as `database, cloud or hard drive` for later retrieval. 

For protecting data at rest, organizations can simply encrypt sensitive files prior to storing them in a database and/or choose to encrypt the storage drive itself.

### In-use 
Data in-use is when it is opened by one or more applications for its treatment or and consumed or accessed by users. 

https://www.sealpath.com/protecting-the-three-states-of-data/

### End to End Encryption
E2EE is when NO ONE is able to monitoring the network, or can see the content of your data when sent over a network Not hacker, Not the Government, Not even the Company (e.g. WhatsApp) that is facilitating the message to sender. It's stronger then encryption in-transit.  

A good example of this is WhatsApp messaging app, where when you send a message to someone, only the receiver is able to read the encrypted message in a plaintext format. WhatsApp cannot read this message. 

### Customer Managed Keys
Is also known as key management with Azure Key Vault. 

TODO: https://stonefly.com/blog/data-encryption-essential-for-data-storage
https://protonmail.com/blog/what-is-end-to-end-encryption/

## Terminology
* x
