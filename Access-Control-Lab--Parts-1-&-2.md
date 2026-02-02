### Objective: 
In this activity, you will get some practical experience with Network Access Control, File-level Access Control, and Remote Access Control.
The orignal document can be found [here](https://docs.google.com/document/d/10U5_WH3VDod_Y4rDY9U209dhliip2F8eN8Uc-aubSZs/edit?usp=sharing)

## Instructions
### Enabling WIndows IIS
You will enable Windows IIS through Windows features, as well as create and access hosted webpages.
1. Open “Windows Control Panel” by searching for it in the windows search bar. Click either “programs” or “programs and features,” then, “Turn Windows features on or off,” where you can enable IIS. 

<img width="475" height="311" alt="image" src="https://github.com/user-attachments/assets/bc67a978-82a4-4e2f-8676-29b8b77e415a" />

2. Start up a browser and enter `localhost` in the URL. You should get the generic splash page for Windows Internet Information Service (IIS). If you ever want to test changes, then use this as a quick spot check.
3. In order to make sure we know which computers and web servers you are dealing with, create a personal page. 
4. Copy the following into notepad:
```
<html>
<body bgcolor="33bb77">
This is FirstName Lastname’s web page … sweet!
</body>
</html>
```
5. Save it to `“C:\inetpub\wwwroot as web1.html”`
> If it says access denied, add permissions on the wwwroot folder (Pro Tip: This is access control in action!) 🡪 Right-click on folder, Properties, add your user if not there, and give full permission for that user. #SharingIsCaring

<img width="439" height="323" alt="image" src="https://github.com/user-attachments/assets/d4468c0d-0261-4c2a-8afc-7aed776dba75" />

6. Test it out by entering localhost/web1.html. You should see your web page.
7. Now check connectivity to neighbor’s pages by browsing for `http://ThierActualIPaddressHere/web1.html`.
8. **Deliverable 1:** Enter and see if you get their page. (Take a Snip of a successful connection)
<img width="515" height="230" alt="image" src="https://github.com/user-attachments/assets/64483a9e-745b-4dab-8a64-7b72cc326c53" />

### Network Access Control
You will use a firewall to get some experience and gain some understanding of the concepts by blocking some hosts and services.
1. Open Windows Firewall, and go to Advanced Settings
2. First, you need to disable a pre-defined rule set up to allow all traffic in for IIS. Look at the firewall rules. Find the one labelled World Wide Web Services (HTTP Traffic-IN) and disable it.
3. Create a new outbound rule to block the use of port 80 on your system.
> Select “New rule,” “port” enter port 80, “block the connection,” block for domain, private, and public, then name the rule “HTTP” before clicking finish.

4. **Deliverable 2:** Attempt to connect to a neighbor’s website page again. This time, the port 80 rule should block it. 
<img width="635" height="609" alt="image" src="https://github.com/user-attachments/assets/c917ede5-6b58-4ece-b9bc-9c05a77c57ff" />

5. Remove your firewall rule, and re-enable the Predefined HTTP rule.
6. Make sure your web traffic works again.

### File level access control
1. Do this part in groups of 3. Only the middle computer creates access rights. The ones on either side will be users in this exercise.
2. On the Windows 10 virtual machine in the middle, create users: 
* Create a user for yourself
* Create a user for neighbor1
* Create a user for neighbor2
3. Now create a folder under `C:\` called “CyberTest”
4. For that folder, set the names and permissions as given below:
* Neighbor1 (use name) read only
* Neighbor 2 (use name) read and write 
Create a document named “SuperSecretPasswordList.txt”, and save it in the folder.
5. In order for your neighbors to access the files, enable remote access.
6. Neighbors should launch the Remote Desktop app.
7. Enter the IP address of the center Win10 VM machine.
8. One neighbor should log in with the Neighbor1 account, and another should log in with the Neighbor2 account. Both accounts should then be used to attempt to edit the document 
9. **Deliverable 3:** Show the instructor that this worked. 
* Take a snip of the result when Neighbor 1 edits (or attempts to edit) the file.
<img width="615" height="393" alt="image" src="https://github.com/user-attachments/assets/be3c5699-f0fe-4337-a840-dd6e953b7644" />

* Take a snip of the result when Neighbor 2 edits (or attempts to edit) the file. 
<img width="334" height="134" alt="image" src="https://github.com/user-attachments/assets/1ac243d3-501e-4ff1-a08e-8f9944131906" />

10. Deliverable 4: Answer the following questions based on your experience in this lab:
* **Why is it important to have multiple layers of security instead of relying on just one? Give a specific example from the lab.**
> If somebody was able to log in and didn’t have any restrictions, then they would be able to do anything. By preventing Jan from editing anything in the cyberTest folder allows for protection of the integrity of the data because he cannot edit it despite being in my system.

* ** When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.**
> When our website is potentially being infested with webscraper bots or a botnet trying to take our website down. 
* **Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?**
> They could edit the financial data and fudge the numbers, or they could go as far as deleting all the data. There is quite a range of what they can do because they are capable of anything with full control.
* **You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?** 
> These simple passwords could be known by several people which would be a nightmare as the user accounts could potentially be accessed by anyone  and used maliciously. Instead, everyone should have their own personal user account and secure and complex password. 
* **Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.**
> Thinking about youtube, instagram, and many other similar social media apps, they use attribute based access controls in order to keep people from editing other people’s videos and profile pages/channels as well as being able to recommend different content to people based on their profile’s demographics, location, interests, types of content that the user engages most with, etc. One of the big things to note for this is a user’s location. Depending on where they are, using ABAC, the platform (and governments) will not allow users to access content that may be banned or prohibited within certain countries as well despite using the same platform/app

