# Access Control lab part 2
In this activity, you will gain practical experience with advanced firewall configuration and security monitoring. You'll analyze system logs from multiple sources (IIS and Windows Event Viewer) to investigate simulated security incidents and create forensic timelines of suspicious activity.
## Instructions
### More Network Access Control
1. Open Windows Firewall Advanced Settings again
2. Look at the top of the window
**Deliverable 1:** Answer the following questions:
**What does "Inbound connections" show for each profile (Domain, Private, Public)?**
* for domain profie, inbound connections that do not match a rule are blocked
* for private profile, inbound connections that do not match a rule are blocked
* for public profile, inbound connections that do not match a rule are blocked

**What is the default behavior… block or allow?**
* The default inbound behaviour is to block connections on all 3 profiles

**Why might this default make sense from a security perspective?**
* in order to prevent any unwanted users from connecting to your network. you want to be in control and want to be the one connecting to different sites an stuff. you dont want sites connecting to you whenever they want. 

3. Create a new inbound rule to block Remote Desktop.
* New Rule → Port → TCP → Specific port: 3389
* Block the connection → All profiles → Name it "Block RDP"

4. Create a new inbound rule to block a specific neighbor's IP completely:
* New Rule → Custom → All programs
* Any protocol → Scope tab
* Under "Remote IP address" → "These IP addresses" → Add [neighbor's IP]
* Under "Local IP address" → "These IP addresses" → Add [neighbor 2’s IP]
* Block → All profiles → Name it "Block [Neighbor 2’s Name]"

**Deliverable 2:** Take a screenshot showing your custom firewall rules list

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/b1f5c350-ecec-4650-93c2-6963cbc18634" />

5. Test both rules:
* Neighbor 1 should now attempt an RDP session to the middle computer.
* Have Neighbor 2 attempt to ping the middle computer.
* Deliverable 3: Take a screenshot of a failed RDP session for Neighbor 1 or Neighbor 2.

**Deliverable 4:** Take a screenshot of a failed ping from the blocked IP address. 

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/0a256190-061f-4f60-956e-46feb13bd57a" />

**Deliverable 4:** Take a screenshot of a failed ping from the blocked IP address. 

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/c64cc061-c34d-43cf-97d3-64d92534ef83" />

### Log Correlation & Attack Timeline
Now you'll act as a security analyst investigating a simulated incident.
1. Have Neighbor 1 perform these actions in order:
* Successfully access your web1.html three times
* Try to RDP with wrong password three times
* Successfully RDP with correct credentials one time
* Access your web1.html once more while RDP'd in
2. Now re-enable your firewall rule blocking port 80 and your rule blocking RDP.
3. Have Neighbor 2:
* Attempt to access your web1.html five times
* Attempt RDP two times
4. Review and analyze IIS logs
* Open File Explorer and navigate to: C:\inetpub\logs\LogFiles\W3SVC1\
* Open the most recent log file (named with today's date, format: u_exYYMMDD.log). You can open this in Notepad. It will show all HTTP requests to your web server
* Look for columns including:
> * date and time - when the request occurred
> * c-ip - client IP address (who made the request)
> * cs-uri-stem - the file requested (like /web1.html)
> * sc-status - HTTP status code (200 = success, 404 = not found)
4. Review and analyze logs in Windows Event Viewer
* Press Windows Key + R, type eventvwr.msc, press Enter
* Navigate to: Windows Logs → Security
* Click Filter Current Log in the right panel
* In the Event IDs field, type: 4624,4625 and click OK
> * Event ID 4624 = Successful login
> * Event ID 4625 = Failed login attempt
* Look for these details in each event:
> * Date and Time
> * Source Network Address (the IP trying to connect)
> * Logon Type (Type 3 or Type 5 = Network Login)
> * Account Name (username used)
**Deliverable 5:** Create an Attack Timeline (well, what would be an attack timeline if we had been attacked…). Fill in entries for:
* All web access attempts (successful and blocked)
* All RDP attempts (successful and failed)
* Example:

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/d35faff2-4871-4aa9-85a1-96531d86b157" />

**Reality:**
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/8b66421d-760a-4db5-9c4e-5f2b5d135434" />

**Deliverable 6:** Answer these analysis questions
**What activity shows up in IIS logs but NOT in Event Viewer?**
* some important activities missed by event viewer but can still be found within IIS logs are IP addresses, time taken, and specific FTP logon failures

**What activity shows up in Event Viewer but NOT in IIS logs?**
* some activities that show up in event viewer but not in IIS logs are system level errors and premature request failures

Which neighbor's blocked web attempts appear in your logs? Why?**
* Lucius' attempts at logging into my machine appear since they are system level rather than just an http get request or something similar. 

If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?**
* that would indicate someone is trying to brute force their way into a computer/system

How many failed login attempts before you'd investigate?**
* i would say after 4 failed logins (within a very short amount of time too) i would begin investigating whose account is being accessed and by who





