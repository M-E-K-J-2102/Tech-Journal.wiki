# Objective:
Students will be able to show they understand the creation and application of Asymmetric keys, as well as provide a summary regarding details about a recent security attack.
# Instructions:
**Deliverable 1:** Detail the following sections of the diagram, each with a paragraph (3-5 sentences). The sections are Key Creation (top left), Ensuring Confidentiality (bottom left), and Ensuring Authenticity (right).

<img width="448" height="315" alt="{C9E5AE15-F922-4BBD-8A8D-E36C3C20C2E9}" src="https://github.com/user-attachments/assets/045796e2-4a60-4160-bbad-6b26ed8e124d" />

### Key Creation
Keys get created by generating a mathematically linked pair of keys. One is public and one is private. The public key can be shared with anyone while the private key is not shared wit anyone and only the owner can see it. Despite both of them being related, one cannot find out the private key by only using the public key. This way, communication can be achieved without compromising the integrity and privacy of the data being exchanged nor needing to share a secret in advance. 

### Ensuring confidentiality
We can achieve confidentiality by encrypting a message with the recipient's public key and once it is encrypted, only the corresponding private key (which is held by the intended recipient) can reveal the original message. Even if an attacker tries to decipher the original message during transmission, they wont be able to read it if they don't have access to the private key. This way the process ensures that sensitive info remains private between the intended sender and receiver.

### Ensuring Authenticity
We can ensure authenticity with digital signatures which are made with the sender's private key. This way, when a sender signs a message, anyone with access to the sender's public key can make sure the message is really theirs and therefore verifiable. This can also help confirm that the message has not been altered in transit or tampered with and making sure the original data is still intact. If verification fails, it will help us know that the message and data have been tampered with because the message is missing the legitimate private key holder's signature.

2. Research a recent security attack, exploit, break-in, or hack that occurred within the last two years. Then, write a short summary of the attack and include the source of your information.

## Source & Summary 
### summary 
The Belarusian Investigative Centre (BIC) is an independent, non-profit journalism media outlet that is operating from Belarus in exile. They provide investigative journalism, fact checking, economic analysis, and more even if it means speaking out against Russian or Belarusian authorities. Because of this, the BIC has been frequently under attack by Russian and Belarusian bots attempting to overwhelm their systems with requests in order to keep them offline and effectively censor them. The outlet has a virtually non-existant cybersecurity budget so they have a very hard time trying to fend off any kind of attack on their database, website, and other systems. Thankfully, they have partnered with CloudFlare under project galileo in order to have them help defend from most basic cyberattacks and let them continue providing unbiased news to the people of Belarus and Russia.

### Sources
* https://www.cloudflare.com/case-studies/belarusian-investigative-center/
* https://investigatebel.org/en
* https://en.wikipedia.org/wiki/Belarusian_Investigative_Center
* https://en.wikipedia.org/wiki/Cyber_Partisans

* **Deliverable 1:** What people or organizations were involved?
> cloudflare, Russian/Belarusian government/military, Micord, The Belarusian Investigative Center (BIC), Cyber Partisans, 
* **Deliverable 2:** How does the technology/vulnerability/malware work?
> DDoS/DoS attacks on company systems and databases as well as their website.
* **Deliverable 3:** What was impacted? What kind of data and/or how much money was taken?
> Web systems and databases were impacted. they had to change database addresses to keep bots from spamming requests and their website was also being taken offline a repeated number of times.
* **Deliverable 4:** What steps could be taken to prevent similar attacks in the future?
> implementing request limits and firewalls from known Russian bot addresses can help reduce the issues they are facing especially with such a limited cybersecurity budget as they are a non-profit
* **Deliverable 5:** How were the different areas of the CIA triad impacted?
> availability has been the most present one being impacted as the whole purpose of these attacks is censorship on Belarusian free press. Additionally, Integrity could have also been impacted since the Russian govt is known to plant various kinds of malware against their enemies or anyone they are trying to censor. It is only a matter of time to see if they have planted something into BIC's systems
