# Network Scanning

**Deliverable 1**: 
`nmap`: Base command used to scan targets for open ports, services, and operating systems. Can be paired with other attributes and parameters to get other specific info
`-sV`: enables version detection, probing open ports to identify specific service software and version numbers
`-T4`: sets an Aggressive timing template, significantly speeding up scans on stable, modern networks by reducing timeout values and allowing faster packet retransmission
`-O`: used to enable Operating System detection
`-F`: Instead of the default scan of the 1,000 most common ports, it limits the scan to the top 100 most frequently used ports for each protocol
`--version-light`: enables a fast, lightweight version detection scan (used with `-sV`). It limits probes to the most likely services, making it faster but less accurate than the default intensity
`10.0.17.1-3`: The range of IPs to be scanned

**Deliverable 2**: 

<img width="507" height="314" alt="image" src="https://github.com/user-attachments/assets/eabdd051-20ca-4219-91da-680a53c482e6" />

<img width="504" height="286" alt="image" src="https://github.com/user-attachments/assets/620ac17d-dadf-41ab-ad57-319a66bc251b" />

<img width="512" height="367" alt="image" src="https://github.com/user-attachments/assets/c190bae2-b4cc-4dd2-8336-7b3e5b6fd4ce" />

What is the IP?
* 10.0.17.5-7
What ports were open?
* 22 tcp
What services were running on open ports?
* SSh
What is the OS?
* Linux 4.x | 5.x 
How many filtered ports were there?
* 0 
How many closed ports were there?
* 99 

**Deliverable 3**: 
1) What additional information could you find out about the services the hosts were running? 
* I can see what port the Open SSH is on and see the exact version it is running
* I can see MAC address and vendor info
* I can see NSE scripts which reveal vulnerabilities, configs, or misconfigurations
2) What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.
* I see port 5555 tcp being open
* others in the class can see this port as well as it is not blocked by the firewall and we are all within the same network

**Deliverable 4**: 
Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?
* being able to see the syn ack reply lets me know that that specific port is open while unanswered handshakes mean ports remain closed. 
Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
* i found the port it is using to be 443 and sending it over to port 42434 
If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
* Noticing many syn packets to multiple distinct ports would let me know there is a connection trying to be established of some sort
* not just that but also incomplete handshakes let me know its not actual clients (whether legit or a botnet etc.) but its just testing for connections 
Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?

<img width="1114" height="558" alt="image" src="https://github.com/user-attachments/assets/7cc93b0e-a92e-4a79-a57d-3276542eb0dc" />

**Deliverable 5**: 
### Research & Reflection
**From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?**
* Exposed open ports/services which Increase attack surface, which can be fixed by closing unnecessary ports and using firewalls. 
* Service/version exposure, which can allow attackers to know what weakneses there are in the system, this can be fixed by keeping systems updated and disabling version info whenever possible. 
* Lastly, weak network segmentation/firewalls as ports are reachable internally by anyone, implementing stricter firewall rules and netowrk segmentation can help prevent people from exploiting the connection.

**How does network scanning help both attackers and defenders? What does this tell you about regular security audits?**
* atackers: they use tools like Nmap to find entry points and vulnerabilities
* deffenders: also use the same tools to identify and fix weaknesses before attackers do

**What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?**
* Quick scan plus is fast and checks common TCP ports. it is best used when we want a quick overview or a routine check
* Intense scan + UDP is slower, and a deeper scan (TCP + UDP, OS detection, versions). Best used when doing a thruough audit or investigating potential vulnerabilities

**Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?**
* Filtered means a firewall or network device is blocking or dropping packets so no clear response is received

**Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?**
* Scanning without permission can be seen as intrusive or malicious activity and some consequences can be from network blocks, to triggering false security alerts all the way up to actual legal trouble depending on who you are scanning.