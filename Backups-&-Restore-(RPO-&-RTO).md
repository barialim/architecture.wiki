When we’re talking about Disaster Recovery Plan and Back ups, its very important for us to consider things such as…

> * **RPO**: How much data can I afford to lose?  
> * **RTO**: How long can I afford to be down?

### Recovery Point Object (RPO)
**RPO**– takes into consideration that we’re taking some sort of nightly back up or maybe back up every 2 hours or maybe taking Replication technology into account.

> How much of data expressed as time you’re willing to lose in the event of a Disaster? 

Say your **RPO = 1 Hour** worth of Data 
There is a Disaster and you’re PRIMARY server is destroyed
However, your Standby DB was updated within the 5 minutes
This is within the 1 Hour RPO
As potentially only 5 minutes’ worth of Data is lost.

### Recovery Time Object (RTO) 
**RTO**– take into consideration the following: 
> * How long we’re going to afford to be down? 
> * How quickly can I bring up the systems back up running and functional for Users? 
> * Do I have a redundant Server handy?
> * Do I have a redundant Data Centre?  
> * Am I taking advantage of VM fault tolerance? 

How much time you’ve before the:
 
> **"System is UP ->  &  Running    -> & Functional for Users"**

Say your **RTO = 5 Hours**, and Disaster strikes. If the system is back up and running in **3 hours**, then you have met your RTO tick
