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
 
<img width="750" height="316" alt="image" src="https://github.com/user-attachments/assets/7f3c764a-beae-4e1f-848d-7e2638594db1" />

The attacker’s CMD window should show the ICMP requests, but no replies. Why? 
* we are sending the requests to the target but the target cannot send them back to us since it is trying to send them to a different address so it wont show up for us in the replies

**SYN-scan/flood** 

<img width="959" height="483" alt="image" src="https://github.com/user-attachments/assets/e1bbfae0-91de-4821-a639-3394128c708d" />

<img width="621" height="478" alt="image" src="https://github.com/user-attachments/assets/8db5fd66-0c5c-4c0c-91a4-14972296e709" />

Can this action be spotted /identified by the target machine as it is happening? 
* yes, there can be monitors/scripts in place to scan for multiple syn requests coming from the same source in order to detect if the system is being pinged.

the attack yeilded the following:
* Packets: 2440
* Time span s: 37,497
* Average pps: 65.1
* Average packet size, B: 84
* Bytes: 203868
* Average bytes/s: 5436
* Average bits/s: 43k

What are the two most common packet lengths? 
* 40-79 was the most common with 2011 and 80-159 was second most common with 381
What is the peak value? 
* 780 packets
When in the capture did it occur? 
* between 27 and 33 seconds
How long did it last? 
* 6 seconds
How does this data compare with the normal traffic statistics you obtained earlier? What are the
differences that might be able to identify a SYN SCAN/FLOOD? 
* normal traffic is able to process a lot more packets at a time in a very efficient manner while syn requests will be handled in smaller quantities over a longer period of time since it is trying to establish connections rather than just load data/handle regular traffic requests