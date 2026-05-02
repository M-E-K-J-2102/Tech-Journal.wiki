**Q15**

<img width="622" height="470" alt="image" src="https://github.com/user-attachments/assets/dd468ecd-8f34-4473-89f0-6b84e771b2ad" />

**Q16**

<img width="1258" height="869" alt="image" src="https://github.com/user-attachments/assets/b125a405-6049-45a4-b920-de55455f92ce" />

**Q17**

(video link)[https://drive.google.com/file/d/182ApP8u7diGnOXo3kzIYXQ4yg_8h3N8s/view?usp=drive_link]

**Q18**

<img width="629" height="477" alt="image" src="https://github.com/user-attachments/assets/bd2cc9ca-0472-48c6-9174-ccc67a8ccbd4" />


**Q29**

<img width="626" height="227" alt="image" src="https://github.com/user-attachments/assets/c7b4fbd1-1d03-40a1-a83d-c127299361ec" />


**Q20**

<img width="1291" height="472" alt="image" src="https://github.com/user-attachments/assets/916da52e-96a2-4685-8ad4-1893706a3df6" />

**Q21**

<img width="570" height="452" alt="image" src="https://github.com/user-attachments/assets/eb7de9ce-c08f-457b-9c38-3c2205225457" />

**Q22**

This log was exported from a Linux server during a routine security review. Review the contents carefully and answer the following questions:

What IP address is responsible for the suspicious authentication activity in this log?
* the address responsible for suspicious auth atcitivity is `10.0.0.44`
How many failed login attempts originated from that IP address? Count only unique failed password attempts, not connection-level errors.
* there were 17 failed password login attempts with many of them being less than a second apart
List at least three different usernames the attacker attempted to use. What does this pattern suggest about the nature of the attack?
* admin, test, and guest were all usernames the attacker tried using. this suggests a brute force attack as the attacker does not seem to know the passwords or usernames and is trying the most basic/generic combinations hoping to get lucky with some credentials that may still be set to defaults
Did the attack succeed? Cite the specific log entry (timestamp and relevant line) that supports your answer.
* yes. the attack eventually succesed after these lines in the logs: `Apr  9 09:15:12 server01 sshd[1319]: Accepted password for jsmith from 10.0.0.44 port 60038 ssh2` and `Apr  9 09:15:12 server01 sshd[1319]: pam_unix(sshd:session): session opened for user jsmith by (uid=0)`
What username was ultimately used to gain access, and is that account a valid system account based on the log evidence?
* jsmith was the username used to gain access. it is a valid account as it was never listed as an invalid user 
Review the activity that followed the successful login. What did the attacker attempt to do, and was it successful? Reference specific log entries to support your answer. 
* the attacker attempted to escalate their privileges once inside the system after running `whoami` and then doing `sudo` and `su`

**Q23**

This is a parsed export of the Security and Terminal Services logs from a Windows server collected during an incident review. Read through the full log and answer the following questions:

What is the IP address responsible for the suspicious RDP activity in this log? How does it differ from the legitimate RDP activity seen earlier in the log?
* the IP responsible for the suspicious RDP is `203.0.113.47`. It differes from legit RDP activity because it does not have a hostname and is not connected from within the internal ip address range

How many failed logon attempts did that IP make before succeeding? What Event ID corresponds to a failed logon?
* there were 8 failed login attempts before successing and it corresponded to event id `4625` 

List the usernames that were attempted during the attack. What does this pattern suggest about how the attacker approached this system?
* administrator, admin, svc_backup, guest were all usernames used to try to login. this suggests the attacker was attempting to target a privileged built in account. the attacker also tried svc_backup which eventually succeeded meaning they had some sort of knowledge about one or more of the users on the system

Which account was ultimately used to gain access? What Event ID and timestamp confirm the session was successfully established?
* svc_backup was used to gain access. Event ID `1149` at 11:33:19 shows this as well as event ID `4624` at 11:33:21. First one is for authentication succeeding, and second one for completing the login

Why is the compromised account particularly concerning, beyond the fact that it was accessed by an external IP?
* the fact that a backup/service account means this account has elevated priviliges. since this is specifically a backup account, that elevated privilege will most certainly mean it at least has read access to all the files 

After the initial session, the log shows a second RDP-related event from the same attacker IP. What happened, and what Event ID reflects it? What might this indicate about attacker intent?
* after the first login, we see an event ID of `4778` which means a session was re-connected to windows. this means the attacker reconnected to the session they had been previously disconnected from which shows us the connection was still up despite the session not being active. we also see that the attacker purposefully ended the session every single time meaning they were probably testing persistence or staging tools 

