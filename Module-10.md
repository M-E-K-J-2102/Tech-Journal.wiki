# Firewalls + IDS/IPS

**Deliverable 1**: 

<img width="434" height="120" alt="{83EB9F4F-C1DC-4145-9879-1EB0D4E5E140}" src="https://github.com/user-attachments/assets/2e3cb903-c2c3-4eb0-8b7c-de347af247d6" />

**Deliverable 2**:

<img width="622" height="149" alt="{8C4F0803-0AC4-4604-83AA-33EDCB95C6A0}" src="https://github.com/user-attachments/assets/2e13193f-67c4-41ac-a593-2314bead91d7" />

**Deliverable 3**:

<img width="489" height="150" alt="{9E8D954B-F634-4A0A-8037-F7A5A2C7EC9D}" src="https://github.com/user-attachments/assets/f19a8ca5-450d-41df-8234-eb074107eb81" />

**Deliverable 4**:

<img width="616" height="155" alt="{20B37BD3-2AF6-481B-96A8-87ECA6AF27DA}" src="https://github.com/user-attachments/assets/fa850c1a-41e2-48f0-8779-3c63f78324a3" />

**Deliverable 5 & 6**:

<img width="816" height="527" alt="{893A373B-085F-48B0-98AB-C4E9B537CF4E}" src="https://github.com/user-attachments/assets/d478905a-2838-4e65-9844-31a2b98e9ba7" />

* A lot of UDP 10.0.17.32 traffic was dropped because of my Network Discovery (SSDP-In) firewall rule which blocks device discovery traffic 
* Additionally, UDP 10.0.17.48 traffic was also dropped because of my File and Printer Sharing (Echo Request) rule which deals with Local hostname resolution traffic 
* Lastly, ICMP 10.0.17.57 was allowed since my File and Printer Sharing (Echo Request) rule deals with it which means ICMP is explicitly allowed (pings work)
** Deliverable 8**:

<img width="663" height="647" alt="image" src="https://github.com/user-attachments/assets/49bd44ed-3fcc-471e-a696-42350735c55b" />

**Deliverable 9**:

<img width="750" height="90" alt="image" src="https://github.com/user-attachments/assets/baa389a2-61f5-410b-b5e7-0b1d9ed1bfc0" />

**Deliverable 10**:
the connection is currently failing since i am actively blocking port 80 on my firewall so whenever i try curling the website, the connection does not go all the way through and times out.

**Deliverable 11**: 

<img width="725" height="80" alt="image" src="https://github.com/user-attachments/assets/8d29b4d9-0519-4e1c-88b3-2e3284e1cbd7" />

