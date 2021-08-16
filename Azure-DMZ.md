# Table of Content

## Overview 
A demilitarized zone (DMZ) network functions as a subnetwork containing an organization's exposed, external facing services. 

### Other names for DMZ
- Perimeter Network 
- Protect Network

### Example of External facing services 
The most common examples being email, 

- **Web servers**: responsible for maintaining communication with an internal database server may need to be placed into a DMZ. This helps ensure the safety of the internal database, which is often storing sensitive information. The web servers can then interact with internal database server through an application firewall or directly, while still falling under the umbrella of the DMZ protections.
-  **FTP servers**: These can host critical content on an organization's site, and allow direct interaction with files. Therefore, an FTP server should always be partially isolated from critical internal systems.
- **Mail servers**: individual email messages, as well as the user database built to store login credentials and personal messages, are usually stored on servers without direct access to the internet. Therefore, an email server will be built or placed inside the DMZ in order to interact with and access the email database without directly exposing it to potentially harmful traffic.
- **DNS servers**: 

### Goal of DMZ network
DMZ network is to protects organization's internal private local-area network (LAN) from untrusted network/traffic usually coming in from the public internet.

Hence, these services are placed into the **monitored subnetwork** to help protect the rest of the network if they become compromised. 

### How's hosts communication managed in DMZ Network
Hosts in the DMZ have tightly controlled access permissions to other services within the internal network, because the data passed through the DMZ is not as secure. 

On top of that, communications between hosts in the DMZ and the external network are also restricted to help increase the protected border zone. This allows hosts in the protected network to interact with the internal and external network, while the **application/backend firewall** separates and manages all traffic shared between the DMZ (_externally exposed services_) and the internal network (LAN). 

### DMZ Firewall in front of DMZ Network
An additional firewall will be responsible for protecting the DMZ from exposure to everything on the external network.

Also known as **"Frontend Firewall"**.
 
### DMZ architecture design
There are numerous ways to construct a network with a DMZ. The two major methods are:

#### Single firewall (sometimes called a three-legged model)

  A modest approach to network architecture involves using a single firewall, with a minimum of 3 network interfaces. The DMZ will be placed Inside of this firewall. The tier of operations is as follows: 
  1. The external network device makes the connection from the ISP
  2. The internal network is connected by the second device 
  3. And connections within the DMZ is handled by the third network device

#### Dual firewall
  
   The more secure approach is to use two firewalls to create a DMZ. The first firewall (referred to as the **“frontend” firewall**) is configured to only allow traffic destined for the DMZ. The second firewall (referred to as the **“backend” firewall**) is only responsible for the traffic that travels from the DMZ to the internal network. An effective way of further increasing protection is to use firewalls built by separate vendors, because they are less likely to have the same security vulnerabilities. While more effective, this scheme can be more costly to implement across a large network.
