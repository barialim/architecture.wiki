![What is DR, FT and HA? ](https://github.com/barialim/architecture/blob/master/dr-ft-ha-res-1.0.png)

#### Overview 
We often think about what can happen if we loss a Server, a router, an application or its component. So we've to think about Redundancy and Fault Tolerance.

#### Redundancy and Fault Tolerance
* **Maintain Uptime**
>Redundancy and FT are very similar ideas to keep things up and running, and maintain uptime. The organization continue to function.  
* **No hardware failure**
>We need to make sure that we don't have a hardware failure. We may want to have redundant server or within a single server, we may want to have redundant power supply. 
* **No Software failure**
>We also need to think about the software that we're running on these systems. We may want to get a software that is able to notify us whenever there is a problem or working in conjunction with another pieces of software running perhaps in a cluster, if one particular software node fails then you've got other pieces of software running on the same network that is able to pick up should a problem occur. 

#### What is Disaster Recovery? 
Disaster Recovery comes into picture when there is a calamity i.e. flood, an earthquake or generally some form of natural disaster.
So when DR happens, the chances are that most likely the whole of region gets effected. 

So we need to think about how do we recover the infrastructure or people. 

> Generally, when DR happens, **cost** is very high and **recovery** time is high too. 
  
#### What is Recovery Time? 
RT in the context of DR is the time it takes to recover the environment in a different Data center/region. 
> RT with just DR configuration is typically **high**. 

#### Redundancy
- Geo-Redundancy 
#### Fault Tolerance 

#### High Availability 
Redundancy doesn't always mean your environment is Highly Available.  
