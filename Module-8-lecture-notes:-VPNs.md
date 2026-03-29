# 28/02/26 Module 8 lecture Notes
### Securing networks
* how do we protect our data while its moving?
All the methods we have discussed have been for endpoints but not for data in transit

### Dedicated Leased Lines
* WAN connection that is non-shared and Physically private
* Expensive 
* not very practical for organizations

### Shared Lines
* Public WAN connections
* where the internet shares its traffice

### VPNs
* creates a virtual tunnel routed through the internet from a company's trusted network to the remote office/workstation
* uses encryption and tunneling
* protects Confidentiality, Integrity, but not Availability
* these two are maintained before the creation of the tunnel
* VPNs encrypt data before passing it through the tunnel to ensure confidentiality of all data sent through

### Advantages
* cost savings
* secure remote access
* seamless integreation
* extranet connections
* low maintenance


### Remote access VPNs
* connection between user and LAN
* Host- to site
* most common
* remote employees once they connect to the internet can use the vpn client to connect to corporate LAN

### SIte to site
* connects LAn to LAN over the internet
* tunnel created between 2 vpn gateways
* vpn gateways are responsible for authenticatio, network traffice, encryption and integrity
* once a VPN gateway recieves encrypted data it strips headers, decrypts content, and relays unencrypted data toward the target host inside the trusted LAN

### Site-to-Site VPN types
#### Intranet Based:
* Creates single internal LAN within organization 
Uses different locations and LANs using VPNs

#### Extranet Based:
* Multiple organizations create additional but limited netowkr access between themselves
* this allows them to share certain resources and access

### Firewalls and VPNs
* traffic comes through the firewall first
* only authentic traffic enters into the vpn tunel
* proper policy and access control

### VPN controls
* VPNs support secured communication over public netowkrs
####each party should know: 
* how they securely communicate
* how they encrypt data
* how they exchange decryption keys
* this way each party can transmit info securely

### VPN protocols
#### 2 steps to the connection 
* **step 1** both parties establish a secure connectio by iding themselves as genuine parties and exchanging keys to support data encryption/decryption and data integrity
* **step 2** data transfer happens with encrypted data where only 2 parties know the keys
#### for a secured connection, vpn protocols should secure:
* tunneling
* data auth
* data integrity
* data encryption
* anti-replay services

### Tunneling
* the encapsulation of data packets within packets
* typically an ip packet is wrapped around a pptp packet (VPN tunneling protocol) and is then later transmitted
* example: you ship a package and use a box within a box. the outer box has one address but the one inside has a different address to be forwarded to

### Data authentication and Integrity
* data auth garantees authenticity of two parties communicationg with each other
* How are the I and A of CIA triad fulfilled?

### Anti-replay services
* prevent adverseries from intercepting and changing packets.
* usually done by assigning a unique sequence number to reach encrypted packet

### network data encryption
#### Site-to-site
* internet protocol security (IPSec)
* Generic routing rncapsulation (GRE)
* multi-protocol label switch (MPLS)

#### Remote access
* Point to point transport protocol (PPTP)
* Layer two protocol (L2TP)
* Cisco L2F
* SSL / TLSs


### Point to point protocol (PPP)
* Full duplex simulations and bi dierectional operation
* two directly connected network nodes can transmit and recieve packets simultaneously
* delivered in order through two seperate channels and provide a common solution for easy connections
* PPTP allows PPP to be tunneled through IP networks* provides congestion control and encryption for PPP packets
* initially designed for ISP to service dial-in lines
* deeded to assign addresses and authenticate users
* how do we get PPP across vairous ISP netowrks?
* PPP is now obsolete due to unfixable voulnerabilities in its MS-CHAPV2 and MPPE encryption which can be cracked in hours

### Layer two tunneling protocol (L2TP)
* PPP's successor
* connections are made up of tunnels and sessions
* while L2TP tunnels and connects, it does not authenticate nor encrypt data

### IPSec
#### 2 main security protocols:
* Authentication Header (AH)
* necapsulating security protocol (ESP)

#### 2 main Modes: 
* tunnel mode
* transport mode (host-to-host)

together, AH and ESP provide the full set of security features for IP, and these are configured in a data structure called Security Association (SA)