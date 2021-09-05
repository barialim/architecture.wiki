# Table of Content
- [Azure Services to speed up your Application](#Azure-Services-to-speed-up-your-Application)
  * [Options for Speeding your apps in Azure](#Options-for-Speeding-your-apps-in-Azure)
- [Load Balancer](#Load-Balancer)
  * [Load Balancer methods](#Load-Balancer-methods)
  * [Load Balancer and Availability Zones](#Load-Balancer-and-Availability-Zones)
- [Security](#security)
  * [Azure Firewall vs NSG](#Azure-Firewall-vs-NSG)
- [Traffic Manager](#Traffic-Manager)
- [Terminology](#terminology)

## Azure Services to speed up your Application

In Azure there are a lot of services for **speeding up** your applications, and some time its difficult to choose the right services for your use cases. 

![Speed up app in Azure](https://github.com/barialim/architecture/blob/master/speed-apps.png)

### Options for Speeding your apps in Azure

- **Azure CDN** (Content Delivery Network): you can use this to get your content file closer to your users. 
- **Azure Cache**: you can use in-memory cache to store data, and have it pull out very quickly
- **Azure Traffic Manager**: you can use it to **Route** traffic from users to applications that are most performant
- **Azure Front Door**: which you can put in **Front of your application**, and can guide your user to your applications; kind of similar to Azure TM but on a different level. Azure FD uses **HTTP(s) stack**, whereas, Azure TM uses **DNS** and other protocols aswell.

### How CDNs uses reverse proxy 
https://www.imperva.com/learn/performance/reverse-proxy/

## Azure Application Gateway 
Azure Application Gateway operate at the application layer (OSI layer 7 - HTTP) load balancing and route traffic based on the incoming URL path. 

![Azure application gateway](https://docs.microsoft.com/en-us/azure/application-gateway/media/application-gateway-url-route-overview/figure1-720.png)

> ✅ For example: So if /images is in the incoming URL, you can route traffic to a specific set of servers (known as a pool) configured for images. If /video is in the URL, that traffic is routed to another pool that's optimized for videos.

### Other names
- application gateway 
- URL-based gateway 

Reference: https://docs.microsoft.com/en-us/azure/application-gateway/overview

## Azure Load Balancer
Azure load balancer operates at the transport layer (OSI layer 4 - TCP and UDP) load balancing and route traffic based on source IP address and port, to a destination IP address and port.

![Azure load balancer](https://avinetworks.com/wp-content/uploads/2018/08/hardware-load-balancer-diagram-2.png)

Load balancer distributes inbound flows that arrive at the load balancer's front end to backend pool instances. These flows are according to configured load-balancing rules and health probes. The backend pool instances can be Azure Virtual Machines or instances in a virtual machine scale set.

> ✅ For example: 

### Other names
- network traffic load balancer 
- transport load balancer 
- hardware load balancer

Reference: https://docs.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
 
### Type of Load Balancers
![Internal & Public Lbers](https://github.com/barialim/architecture/blob/master/azure-internal-public-lbers.png)

#### Public 
A public load balancer can provide outbound connections for virtual machines (VMs) inside your virtual network.

It simply means, opening a public gateway via public IP address to your private IP address. 
 
#### Internal 
Directs traffic only to the resources that are inside an Azure Virtual Network or that uses a VPN to access Azure Virtual Network. 

Internal load balancers are used to load balance traffic inside a virtual network. A load balancer frontend can be accessed from an on-premises network in a hybrid scenario.

![multi-tier app using both lbers](https://docs.microsoft.com/en-us/azure/load-balancer/media/load-balancer-overview/load-balancer.svg)

Figure: Balancing multi-tier applications by using both public and internal Load Balancer

### Load Balancer methods 
- **Global Availability**<br/>
  Basically the way this method works is that it looks at the virtual servers in the pool.<br/> 
  Say there’s virtual server “**A**” and virtual server “**B**” (**“A” being the first option**).  If both of these options are passing healthchecks and are available, ALL traffic would go to “A” until the healthcheck fails to “A”.  If “A” fails, all traffic would go to “B” virtual server until “A” becomes available again.

- **Round Robin**<br/>
  Round Robin distributes requests by going down the list, top to bottom, of pool members, distributing connections evenly on **all members** (servers)

- **Topology**<br/>
  The GTM distributes DNS requests using **proximity based load balancing**. This is determined by comparing location information in the DNS message to the topology records configured in a topology statement.

- **Weight Round Robin**<br/>
  Weight Round Robin "**also known as RATIO**". With this method you assign ratios to servers depending on their ability to perform.  You could have 2 servers that perform really well that may take on twice as many connections and 2 servers that don’t do well take on half as much.  This keeps servers that can’t handle the loads needed from getting overwhelmed.

### Load Balancer and Availability Zones
see here: https://docs.microsoft.com/en-us/azure/load-balancer/load-balancer-standard-availability-zones#zonal

## Security 
https://docs.microsoft.com/en-us/azure/security/benchmarks/security-control-network-security

### Azure Firewall vs NSG
https://darawtechie.com/2019/09/05/azure-firewall-vs-network-security-group-nsg/
https://social.technet.microsoft.com/wiki/contents/articles/53658.azure-security-firewall-vs-nsg.aspx

## Traffic Manager
It's for external traffic from public internet. 

### What type of traffic can be routed to TM 
See: https://docs.microsoft.com/en-us/azure/traffic-manager/traffic-manager-faqs#what-types-of-traffic-can-be-routed-using-traffic-manager
For internal cross-region traffic, see: [Azure Cross-region load balancer](https://docs.microsoft.com/en-us/azure/load-balancer/cross-region-overview)

## Terminology 
* **Bandwidth Throttling**: is when your internet provider deliberately slowing down your internet possibly after customer reaches its monthly data limit.  
  * How to stop throttling: use VPN as it encrypt your online activities/traffic. This way your Internet Service Provider (ISP) will not be able to see your encrypted traffic, and it cannot be discriminated.
  * [API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html): Some API Gateways provide **throttling filters** to throttle request to your backend API to limit the number of request at a specific period of time to prevent your API from being overwhelmed by too many requests. 
 
