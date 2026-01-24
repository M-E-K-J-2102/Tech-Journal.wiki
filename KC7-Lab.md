## KC7 Cyber Detective Game Documentation
This page will serve as a place to store documentaiton for what steps i took and how i managed to solve different KC7 clues and queries.
***
### Module 1
#### Q5
This was the first part where I had to use a query and I used the clues they told us that the attack had been between a specific time frame so I tried querying for any logs that were generated during that time window to narrow down any possible suspects. The attacker was trying to get a hold of Dwake's email address and other information about his personal life

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/7fcd2e17-1819-43ea-8cb7-daac6955ca0b" />

#### Q12
Once the attacker managed to get Dwake's info, he used this to change Dwake's account's password in order to gain access to his social media and incriminate and post things that would humiliate and damage his reputation.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/71290a28-f14c-4ef7-947c-bedc961d6c33" />

### Module 2
#### Q3
We were able to trace an attacker's IP address to a specific domain which led us to some phishing emails.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/c72b1fdd-e6de-47ea-a09c-03a4c9902a7a" />

#### Q5
Turns out, the phishing emails were being sent to owl records in order to target and gain information from many of the label's rappers. however, many emails sent were being flagged as clean even though they were in malicious intent allowing for Dwake to click on the phishing link thinking it would be to schedule a studio session with GhostWriter. 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/6e07e71b-31e7-4e5d-bb94-6b58a16f1437" />

#### Q16
After digging though the company logs and trailing the links that accessed the phishing link in the emails, we were able to notice that Dwake clicked on the phishing link and gave GhostWriter all his login info.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/92f898ec-5aaa-4f1e-9e25-30494fe81b9e" />

#### Q21
after gaining access to Dwakes compuer, the attackers were able to gain access to all his secret and private files which just further exposed him and the company making him cave in into a truce with Present. 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/f46d6f6c-b86d-428a-86e5-5b4e8ed44307" />
