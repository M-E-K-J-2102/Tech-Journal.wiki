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
Deliverable 4:
Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?
Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?
