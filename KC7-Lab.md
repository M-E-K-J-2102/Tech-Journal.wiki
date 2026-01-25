## KC7 Cyber Detective Game Documentation
This page will serve as a place to store documentaiton for what steps i took and how i managed to solve different KC7 clues and queries.
***
### Module 1 enough beef for a burger
#### Q5
This was the first part where I had to use a query and I used the clues they told us that the attack had been between a specific time frame so I tried querying for any logs that were generated during that time window to narrow down any possible suspects. The attacker was trying to get a hold of Dwake's email address and other information about his personal life

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/7fcd2e17-1819-43ea-8cb7-daac6955ca0b" />

#### Q12
Once the attacker managed to get Dwake's info, he used this to change Dwake's account's password in order to gain access to his social media and incriminate and post things that would humiliate and damage his reputation.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/71290a28-f14c-4ef7-947c-bedc961d6c33" />

### Module 2 less beef, more phish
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

### Module 3 welcome to Valdoria
#### Q7
After being hired by the Valdorian Times, we saw that there are 100 employees in the company, and that the editorial director is Nene Leaks. We also saw that the director of news operations, Lois Lane, had been visiting many different websites having to do with hiring or job applications for unknown reasons.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/f86d3ecd-5bcf-4801-b8df-65c014c29533" />

#### Q10
Once we were able to pinpoint the different job sites Lois lane was accessing, we saw that there was also 58 different employees with the name Mary accessing these same websites with failed authentication attempts indicating someone was trying to impersonate one of the Mary's in the company

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/ef0fad88-66ef-48ee-abbb-029d6d50f831" />

### Module 3 plenty of phish 
#### Q2
We figured out that the person who approved the paper for being released was Sonia Gose, the senior editor. except it was not her, rather the attackers who had gained access to her machine

<img width="00" height="300" alt="image" src="https://github.com/user-attachments/assets/a85faa5e-69fc-4c27-be68-4b80a925df7e" />

#### Q10
Sonia got a phishing email and she clicked the link allowing for malware to be downloaded on to her machine. we were able to confirm she did download and run the script despite it allowing attackers control of her machine

#### Q15
We saw that the script the hackers installed on Sonia's machine is a script that invokes plink which essentially establishes a tunnel between the attackers and the infected machine allowing them to keep exploiting, manipulating, and extracting data on Sonia's computer

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/6aaf3530-d938-4d2d-bdba-084c8ddb42a7" />

#### Q24
Thankfully, we were able to log the attacker's login info and establish a trace to them through the tunnel. They dont know who'se computer they have infected nor the privilliges associated with it as they are running multiple discovery commands which eventually led us to a dead end. They were not after Sonia's compuer.

### Module 4 A scandal
#### Q2
Turns out the suspicious email address was sending emails to other people within the company specifically the intern Ronnie amongst other company employees

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/3ef83413-bc03-4b7f-8ee0-91296ea89398" />

#### Q17
After doing some more digging around, Ronnie did not in fact ever see the fake story file nor did he download it at all. this is clear evidence of hands on keyboard and it has significantly affected the company and its reputation. 

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/6709f179-1c94-4dc3-8c4c-77c3da625b09" />

#### Q18
The attackers were trying to get the fake story published so they managed to change the file name and replaced a real file with a real story meant for publishing with the fake story

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/c463e3fb-711d-4708-a880-01ba4b5f8648" />

#### Q25
We also noticed that not only did the attackers disguise the fake paper as something to be posted but also stole ronnie's memes from his computer. thankfully, we were able to trace the stolen files to where they had been uploaded by the attackers and subsequently used that domain to see if any other employee data had been posted there which thankfully it was not.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/07db0588-6c44-48e6-95f6-a5f111d6382c" />
