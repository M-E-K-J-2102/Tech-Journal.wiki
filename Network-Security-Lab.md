# Wireshark – SYN Scan – Packet Spoofing
**1. Exploring Packets**
In the first packet, what is the source (browser, or web client) IP address? 
* 145.254.160.237
What is the destination (web server) IP address? 
* 65.208.228.223
What is the length? (value in length Column)?
* 48 for total length, 5 for header length
Can you find the TCP 3-way handshake? What packet numbers does it use? 
* 1,2, and 3 (SYN, SYN/ACK, ACK)
What packet does the HTTP protocol show up in? 
* 4
What Web Server application is in use here? (Hint: Packet Details) 
* Apache

**2. Headers**
What is the source MAC address? 
* 00:00:01:00:00:00
What is the destination Mac address? 
* fe:ff:20:00:01:00
What is the length of this header?
* 4
What is the TTL? 
* 128
What is the Total length? 
* 48
What is the Protocol field? (just the protocol, not the number)
* TCP
What TCP ports were used in this conversation? 
* Source port 3372 and dst port 80
What is the size of the TCP header? 
* 5
How much data is sent?
* 479 bytes

**Ststistics**
Average packets per second (pps) 
* 1.4 captured, 1.1 displayed
Average packet size (Bytes) 
* 584 captured, 609 displayed

**Normal Traffic Baseline**
Packets: 34685
Time spans: 75
Average pps: 458.2
Average packet size, B: 938
Bytes: 32529817
Average bytes/s: 429k
Average bits/s: 3437k

under Statistics/Packet Lengths, what are the 2 most common categories?
* 1280-2559 was most common with 21962 and 40-79 was second most common with 6584
What is the peak value (see example below)? 
* 5575 packets/s
When in the capture did it occur?
* 64 seconds in
How long did it last?
* almost instantaneous 1 second

**IP Address Spoof**

<img width="959" height="378" alt="image" src="https://github.com/user-attachments/assets/3e550f12-fa67-433c-bfc4-f30a410015ce" />
 
<img width="959" height="187" alt="image" src="https://github.com/user-attachments/assets/44daf802-3e3d-40fd-9955-3ede92e2541c" />
