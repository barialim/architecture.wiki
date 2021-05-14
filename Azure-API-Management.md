# Table of Content
- [Overview](#overview)

## API Management 


### Management vs Gateway 
Let's first understand the difference as sometimes they mean the same thing but used interchangeable.
 
**API Management**
- APIM is what it says on the tin. It's about managing your APIs. Its related to the [API lifecycle](https://nordicapis.com/a-guide-to-api-lifecycle-management/). 
- APIM is about setting policy, its about what needs to happen as in what should be enforced from security pov. 
- Its been able to visualize that stuff, and get analytics on it. 
- And off-course provide documentation like developer portal, so people can find your APIs, and then consume your APIs.

**API Gateway** 
- The Gateway; its job is to actually run the traffic. So it takes those policies, and enforces them.
- So it does Authentication and Rate limiting, routing requests to the backend, and last but least, handles exception handling. 

## API Gateway
Before we deploy an API Gateway, let's understand some of the functions of API Gateway.

### APIG essentials functions 
- **TLS Termination** - you want to handle HTTPs e2e, or terminate it. It's upto you. 
- **Client Authentication** - making sure that request coming into your API environment are genuine clients.  
- **Fine-grained access control** - fine-grained on those requests, check whether this client request access this API/endpoint. 
- **Request Routing** - 
- **Load Balancing** - is another bcoz you're going to have deployed more-than one thing deployed. 
- **Rate limiting** 
- **Service discovery of backends** - service discovery goes hand-in-hand with LBer like what are the available backends for a particular API service. 
- **Request/response manipulation** - provides some form of header/body transformation if you've a legacy backend. 

### APIG deployment Patterns 

1. **Edge Gateway**

   We'll start off with classic Edge gateway. If you've ever deployed a Lber or even a Reverse Proxy. It looks kind of familiar. For example, if you've a client, it makes a call, APIG sits in the middle and sends the request to the right place. Which looks something like below...

   ![edge-gateway-api](https://github.com/barialim/architecture/blob/master/edge-gateway-api.png)
   
   Lets bring in Microservices to the picture. As you can see at this point we had added another capability to our gateway called **"Facade routing"**. So suppose in this case our existing **API A** has a new capability; a new endpoint that is actually implemented as a microservice. 
   ![edge-gateway-microservice](https://github.com/barialim/architecture/blob/master/edge-gateway-microservice.png)    

   Now what happens when we want **API A** want to make a call to **Microservice D**. Now you can see there is No "Rate limiting" or "Authentication" in place. Also if you want to do Load balancing and write that into your API, then you're in for some trouble. 
  ![edge-gateway-api-microservice](https://github.com/barialim/architecture/blob/master/edge-gateway-api-microservice.png)    

2. **Two-Tier Gateway**
   Now to introduce two-tier gateway. 

 



## Azure API Management
APIM is a fully managed PaaS service, 
