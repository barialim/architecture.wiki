### How to choose Azure Services to speed up your Application?

In Azure there are a lot of services for **speeding up** your applications, and some time its difficult to choose the right services for your use cases. 

![Speed up app in Azure](https://github.com/barialim/architecture/blob/master/speed-apps.png)

### Options for Speeding your apps in Azure

- Azure CDN (Content Delivery Network): you can use this to get your content file closer to your users. 
- Azure Cache: you can use in-memory cache to store data, and have it pull out very quickly
- Azure Traffic Manager: you can use it to **Route** traffic from users to applications that are most performant
- Azure Front Door: which you can put in **Front of your application**, and can guide your user to your applications; kind of similar to Azure TM but on a different level. Azure FD uses **HTTP(s) stack**, whereas, Azure TM uses **DNS** and other protocols aswell.

 

 