## Reflection

#### 1. Describe the complete attack path you took from initial reconnaissance to gaining SSH access. What were the critical steps?
- We first started combing through different web pages from our kali vm. We went to http://10.0.17.5/ and checked the index, LinkedIn, and Github pages within the domain. This let us gather info about the company such as key employees (terrible confidentiality practices in linkedIn), and were able to find that the company was using version 2.4.49 of apache. This allowed for us to know the vulnerabilities within their systems as this apache version has known weak points that we were able to exploit. 
- After looking into the vulnerability, we saw that it gave room to exploiting the public facing application. Through the use of a MITRE ATT&CK. 
- Now, we were able to perform a network scan to notice an open SSH port by running nmap -sV -sC -p- 10.0.17.5. 
- Now that we could see into their network traffic, were inside their SSH, and knew some of the key employees and their roles, we were able to gather a username with elevated privilege on the system. We decided to use arodriguez’s username as he had enough credentials to get us through.
- We got lucky and had one of our friends slip us an encrypted password which they believe belonged to the privileged account we were trying to acces so after bruteforcing a caesar cipher, we were able to determine the account’s password and get access to the account. 
- Now that we had everything we needed, we were able to find the files that contained the executive decision to keep the server running despite all the vulnerabilities. Showcasing everyone that it was a poor decision to make as we were able to make our way in.</div>


#### 2. If you were TechNova's security team, at which stage do you think you could have detected this attack? How?
- I believe we could have detected this attack when we noticed users entering our network through the apache vulnerabilities. Additionally, if TechNova’s security team was actually paying attention, they would try to urge employees or conduct some sort of training to keep them from leaking critical information about company systems. 
- The Nmap scan would have probably been the initial thing to have noted our network off that someone was looking into us. 


#### 3. Rate the severity of the Apache 2.4.49 vulnerability on a scale of 1-10. Justify your rating using CVSS scores and business context.

- 7.5 was what the CTO gave for the CVSS. The server was said to have been isolated in a test subnet.

#### 4. After reading the risk acceptance form, explain WHY TechNova chose to keep the vulnerable server running instead of patching immediately.

- They chose to keep it running to maintain their client of MegaCorp. If they decided to migrate then the client would possibly be lost due to poor service, and they would take their business to a competitor.

#### 5. Do you agree or disagree with TechNova's decision? Support your answer with specific reasoning about business vs. security trade-offs.

- A large client would potentially be lost if they went about migrating the service since the client was still using 2021 infrastructure. They decided to keep the old server running until the contract with the client renewed, in which case they would then do the job of migration to prevent doing all the work for nothing. Their reasoning was more focused on the business aspect of things, rather than the security side of things. From a security perspective we do not agree as they compromised the security of their client to keep their client.

#### 6. What compensating controls (safety measures) did TechNova put in place to reduce risk while keeping the vulnerable server running?

- They made an internal isolated test server with no external exposure, which gets monitored weekly by a security team. This alone was not enough to keep systems secure. They should have implemented security controls in multiple other areas 

#### 7. Are these compensating controls adequate? What additional controls would you recommend?
- I don’t think so, we were able to get into the system and we are not internal. Training staff would be the best course of action, as most of the information that was used to get into their system was provided by their website/personnel.

#### 8. Is it ethical for a company to knowingly run vulnerable systems?
- It seems extremely unethical for a company to continue running on systems that can be easily exploited and hacked, putting users personal information at a known risk should never be done, as this can lead to heavy losses. 

#### 9. Under what circumstances is this acceptable vs. negligent?
- The only circumstances that make this acceptable is when action is put in place in order to halt or mitigate damage and risk from known vulnerabilities. Sometimes upgrading or transferring over to new services may cost more than setting up defenses. Negligence occurs when the company knows about the vulnerabilities, does nothing about it, and continues to go as business as usual. 


#### 10. If TechNova were breached by a real attacker, should the leadership team face legal consequences? Why or why not?
- They chose to continue the current environment up until their legacy client renewed the contract, meaning that they knowingly stayed vulnerable without doing anything, putting all their systems at risk for profit. If they were breached, the leadership should face legal consequences.> 