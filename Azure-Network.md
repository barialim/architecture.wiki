# Table of Content
- [Overview](#overview)
- [High Availability](#High-Availability)
  * [How to achieve HA](#How-to-achieve-HA)
    * [Best Practices for achieving HA](#Best-Practices-for-achieving-HA)
- [Terminology](#terminology)

## Overview 

## High Availability 

### How to achieve HA 
A HA system should be able to quickly recover from any form of failure state to minimize interruption/outage for the end user. 

#### Best Practices for achieving HA 
- Eliminate single point of failure ⭐ 
- Ensure that all systems and data are backed up for simple recovery 
- Use load balancing to distribute application and network traffic across servers or other hardware. 
- Continuously monitor the health of backend server
- Distribute resources geographically in case of power outages or natural disasters. ⭐ 
- Implement reliable crossover or failover In terms of storage, a redundant array of independent disks (RAID) or storage area network (SAN) are common approaches.
- Set up a system that detects failures as soon as they occur.
- Design system parts for high availability and test their functionality before implementation.



## Terminology 
* **Bandwidth Throttling**: is when your internet provider deliberately slowing down your internet possibly after customer reaches its monthly data limit.  
  * How to stop throttling: use VPN as it encrypt your online activities/traffic. This way your Internet Service Provider (ISP) will not be able to see your encrypted traffic, and it cannot be discriminated.
  * [API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html): Some API Gateways provide **throttling filters** to throttle request to your backend API to limit the number of request at a specific period of time to prevent your API from being overwhelmed by too many requests. 
 
