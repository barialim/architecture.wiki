## Global Availability
Basically the way this method works is that it looks at the virtual servers in the pool. 

Say there’s virtual server “**A**” and virtual server “**B**” (**“A” being the first option**).  If both of these options are passing healthchecks and are available, ALL traffic would go to “A” until the healthcheck fails to “A”.  If “A” fails, all traffic would go to “B” virtual server until “A” becomes available again.

## Round Robin
Round Robin distributes requests by going down the list, top to bottom, of pool members, distributing connections evenly on **all members** (servers)

## Topology
The GTM distributes DNS requests using **proximity based load balancing**. This is determined by comparing location information in the DNS message to the topology records configured in a topology statement.

## Weight Round Robin (also known as RATIO)

With this method you assign ratios to servers depending on their ability to perform.  You could have 2 servers that perform really well that may take on twice as many connections and 2 servers that don’t do well take on half as much.  This keeps servers that can’t handle the loads needed from getting overwhelmed.
