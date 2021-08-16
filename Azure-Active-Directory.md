## What is Azure AD? 
While they share a similar name, Azure AD is not a cloud version of Windows Server Active Directory. It's also not intended as a complete replacement for an on-premises Active Directory. Instead, if you're already using a Windows AD server, you can connect it to Azure AD to extend your directory into Azure. This approach allows users to use the same credentials to access local and cloud-based resources.

![Azure AD vs Windows AD server](https://docs.microsoft.com/en-us/learn/modules/manage-users-and-groups-in-aad/media/2-azure-vs-windows-ad.png)

A user can also use Azure AD independently of Windows AD. Smaller companies can use Azure AD as their only directory service to control access to their applications and SaaS products, such as Microsoft 365, Salesforce, and Dropbox.

> ⚠️ NOTE: Keep in mind that this approach doesn't provide a completely centralized administrative model - for example, local Windows machines would authenticate using local credentials. Users can write applications to use Azure AD and provide authentication and authorization to be administered by a user in a single place.

## Directories, subscriptions, and users
Microsoft offers several cloud-based offerings today - all of which can use Azure AD to identify users and control access.

Microsoft Azure
Microsoft 365
Microsoft Intune
Microsoft Dynamics 365
When a company or organization signs up to use one of these offerings, they are assigned a default directory, an instance of Azure AD. 

## Reference 
- https://docs.microsoft.com/en-us/learn/modules/manage-users-and-groups-in-aad/2-create-aad