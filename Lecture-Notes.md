## 20/01/26 Module 2 Lecture notes

##### *is*

## Review
### What is Information Security?
* The processes and methodologies that are designed to protect sensitive info or data
* prevents un-authorized access, misuse, disclosure, destruction, disruption, etc.
* Must be implemented holistically in order to properly work
* Confidentiality, Integrity, Availability (CIA)
* info sec, comp sec, data sec, info assurance are interchangeable terms

### Objective of InfoSec
#### What is the purpose of infoSec?
#### What are we trying to protect?
* to protect info, people, systems, resources, and hardware that stores, transmits, and processes data

#### What happens when systems are breached?
Even with just a password a lot of harm could be done. If a company does not have a zero trust policy, that one password (thinking of a big company thats thousands of passwords that need to be protected) could give access to critical company systems like employee info databases, projects and confidential files, and so many more things. If this one password belonged to an electrical facility employee, this could wreak havoc on a city or even an entire region by shutting down power to millions of people, purposefully tampering or sabotaging safety/falesafe systems.

## Layers of security
### Communications
* TCP/IP
one of the most important kinds of security nowadays since all communication is virtual whether it be through the internet or within company systems/networks. Whichever it may be, there is data being transmitted and it must be a guarantee that it get to its recipient safely and unhampered during transmission
### physical
* Physical security
this refers to the non-digital ways of securing buildings, using locks, keycards, access codes, biometrics, doors, fences, walls, cameras, etc. to keep unwanted individuals outside of any area they should not be in. 
* hardware security
hardware security is a kind of physical security but is more tailored towards the protection of digital systems like server rooms rather than the overall objective of keeping unwanted people out of a building or specific area
### software
This kind of security specifically deal with OS security, Application security, software utilities and tools, and can even include the very tools used for providing infosec. Essentially, the more devices there are present, the more software there is which means more points where attackers can infiltrate, tamper with, or steal.
### people
one of the biggest fail points since everyone is different and has different levels of understanding regarding technology. Unlike a machine or code, you need to keep them alerted and trained so they dont open phishing links or fall victim to social engineering. It is important to keep people aware of risks like opening random .exe files, keep them interested in wanting to keep things secure, and train them on how to respond to different forms of potential attacks/

in short, all these systems need to work in tandem. You cant just invest only in physical security as it can easily be bypassed through many different ways no matter how good your physical security is. If an employee who did not know what a phishing link is clicks on it, it wont matter since attackers could already get plenty of data from that one unknowing employee. 

### Common threats
* Malware
* Ransomware
* Phishing
* Insider Threats
* DoS/DDoS attacks
* SQL injections
* zero day attacks/exploits
* Social Engineering
* Keylogging
* ID cloning/spoofing

** we dont need to protect ourselves against all possible threats but rather all relevant threats that may cause the company harm **

### Important Terms and Security Frameworks
* **Authentication:**  the process that companies use to confirm that only the right people, services, and apps with the right permissions can get organizational resources.
* **Authorization:** The right or a permission that is granted to a system entity to access a system resource.
* **IDS:** An intrusion detection system (IDS) is a network security tool that monitors network traffic and devices for known malicious activity, suspicious activity or security policy violations.
* **IPS:** An Intrusion Prevention System (IPS) identifies malicious traffic and blocks it from entering the organization's network. 
* **Hardening of Servers:** The server hardening process reduces your business' attack surface and helps you guard against ransomware, malware, and other cyberthreats. 
* **Access control:** a data security process that enables organizations to manage who is authorized to access corporate data and resources.
* [**SO/IEC 27001:2013**](https://en.wikipedia.org/wiki/ISO/IEC_27001): Specifies a management system that is intended to bring information security under management control and gives specific requirements.
* [**NIST Special Publication 800-39**](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-39.pdf): Managing Information Security Risk 
* [**NIST Special Publication 800-53 Revision 4**](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf): Security and Privacy Controls for Federal Information Systems and Organizations.
* [**SABSA**](https://en.wikipedia.org/wiki/Sherwood_Applied_Business_Security_Architecture): “methodology for developing business-driven, risk and opportunity focused Security Architectures at both enterprise and solutions level that traceably support business objectives.”

## Scenario
New network with 20 computers, a webserver, DB server, and email server. No security on any system except for default passwords. We go live in 1 hr...
what to do in 1 hour:
* Attempt to protect the servers. there are less of them so should be faster than trying to protect the computers
* Computers already have passwords (thankfully) but implementing MFA would not hurt 
what other things get implemented as we go:
* encryption and firewalls should be top priority to finish implementing if not done within the hour
* train employees on the new systems and how to ensure they stay secure
* urge them to change their default passwords
* move physical servers/databases to a secure room/closet/data room with restricted access

## Security Implementation Cycle
* Start of with the risk assessment. where should we invest money? where will it be most beneficial/valuable/ROI?
* Plan how to deal with risk. do we have the architecture and what can we do with what we have right now?
* Gap analysis. what do we have, what do we need to build/implement to get where we wanna go
* Integration & deployment.
* Operations. Create procedures and policies for managing the new implementation correctly, effectively, and securely
* Monitoring/forensic analysis. See what is working, what needs tweaking, and monitor what seems to be under threat and how to up our defenses if needed
* Legal compliance and audit. Make sure you are adhering to compliance standards, managing data lawfully and are far from a position where you can get fined or made to cease operations due to malpractice.
* Crisis management. know why we need a new security implementation, how to implement it and how it will benefit the company so we can then start the process all over again.

### Risk assessments
There are amny ways of making risk assessments such as the methods used and the end goals achieved. What is the risk appetite, how many systems are meeting it, and where can we allocate cyber budget to lower risks wherever possible?
* assess risks across the entire organization (all layers) 
* find vulnerabilities and threats 
* see what current controls are in place
* sum up findings in non technical terms for board analysis and approval of cybersecurity budget

### Mind the gap analysis
employees come, go, and change positions within their companies so we need to make sure that there wont be any sort of disruptions when these changes take place. Good things to check in are periodical gap analysis such as implementation of policies, revision of procedures, and effectiveness of existing protective mechanisms

### Monitoring
Nowadays there are many good tools both open sourced and paid tools that help monitor data whether it be logs, network traffic, user logins, etc. while back then it was much harder and costlier to implement these levels of security.
This must be done on a timely basis as it may lead to systems not being usable or available. Log analysis being carried out may create newer defensive mechanisms and procedures to avoid incidents happening again

### Legal Compliance (Fines)
biggest threat to an organizations existance is non-compliance to legal reqs. No matter how big the organization is, it can still take a hit on revenue, preformance, PR, credibility, etc. for not complying with these systems. 
Some legal compliances include: 
* GDPR
* SOC 2
* HIPPA
* PCI
* ISO 27001
* CCPA

### Crisis management plans
These are not just limited to natural disasters or a fire in the building. These also address what to do in case of an attack, breach, leak, system outage, etc. it helps everyone know their role and how to efficiently regain control and security of any data, assets, and information that may have been at risk as well as keeping unwanted people out  