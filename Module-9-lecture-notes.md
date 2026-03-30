# Network Security Lecture Notes

### Common networking components: 
* Data: what is being sent
* host/reciever: where the data is sent from or goes to
* medium: how the data is being transmitted (wired/wireless)
* protocol: a set of rules that styandarizes device communication

### Basic netowrk Topologies
* **Bus**: uses a single cable for all data
* **Ring**: all network wraps around with a circular direction of traffic
* **Star**: uses a single netowkr device to centralize network traffic
* **Mesh**: uses redundant connections
* **Hybrid**: a combination of multiple topology types

### Network Types
* Personal Area Network (PAN) bluetooth
* Local Area Network (LAN) PC1 - PC2
* Wide Area Network (WAN) multiple Lans
* Metropolitan Area Network (MAN) a whole city

### OSI model
Physical Layer (Layer 1): 
* Transmits raw, unstructured bitstreams (1s and 0s) over physical mediums (cables, electricity, radio waves).
Data Link Layer (Layer 2): 
* Organizes bits into frames and handles node-to-node data transfer on the same network (e.g., Ethernet, MAC addresses).
Network Layer (Layer 3): 
* Handles routing and logical addressing, determining the best physical path for data packets across networks (e.g., IP).
Transport Layer (Layer 4): 
* Manages end-to-end communication, segmentation, error control, and flow control (e.g., TCP, UDP).
Session Layer (Layer 5): 
* Manages sessions (connections) between applications, handling establishment, maintenance, and termination.
Presentation Layer (Layer 6): 
* Translates, encrypts, and compresses data to ensure it is usable by the application layer.
Application Layer (Layer 7): 
* The top layer, providing network services directly to end-user software applications (e.g., HTTP, FTP)

### Network threats
#### Internal:
* Out of sate security
* employees

#### External
* Nation state
* cyber criminals

#### Common Terms
* vulnerability is any weakness in the network and devices
* threat is ewhat can go wrong because of the exploit of vulnerabilities or attacks on assets
* attack is an unauthorized action with intent to cause damage, hinder, or breach a network's security

### Network Vulnerabilities
* networking devices
* security devices
* protocols
* weak policies
* improper configuraiton

### Protocols
Each protocol has a Name, RFC number, default port number, and uses TCP or UDP
**Three way handshake***:
PC-1: sends a SYN request asking for permission to connect
PC-2: responds with a SYN/ACK if open for connection
PC-1: sends ACK to then begin the conneciton

### How networks are attacked
* attackers need information about:
* network layout: topologies
* hardware/software
* configuration settings
* open ports + services
* vulnerabilities

### DDoS vs DOS
* Denial of Service: one source is used to take down or slow down services
* Distributed Denial of Service: multiple sources are used to take down or slow down services

### TLL floods
time to live floods involve th eattacker manipulating the IP headers TTL field which will aid in overwhelming the system. Attackers also may use shorter TTLs to force frequent routing updates

### Man in the middle
these attacks take advantage of weak encryption to insert themselves between a source and destination. this would intercept communications allowing attackers to read, delete, or alter data before reaching its destination

### Other network attacks
* Spoofing - a device on a network claims a fake source or destination address
* tunneling - bypassing network traffic control (SSH, VPNs, etc.)
* session hijacking - attacker takes over a valid session between the user and server

### How to protect a network
* implement defense in depth
* firewalls
* network segmentation
* subnets
* VLANs
* session management
* Admin Accounts
* change all default configurations
* create and enforce appropriate security policies such as password requirements
* user/employee training to avoid phishing emails