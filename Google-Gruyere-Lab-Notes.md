# Objective:
In this activity, you will get to navigate the Google Gruyere project and carry out some exploits allowing you to do various types of injection attacks.

# Instructions:
## Part 1: Open Gruyere
1. In a web browser navigate to the Google Gruyere website at https://google-gruyere.appspot.com/.
2. Click on the “Continue” button at the bottom of the page. Keep this page open, this will be where you can find challenges along with solutions 

3. In a new tab, open https://google-gruyere.appspot.com/start.
4. Click the start button. You should see a very plain homepage:

5. Click on the “sign up” option in the top right corner of Google gruyere. Create two new accounts with basic and memorable credentials. 
6. Sign into one of the created accounts and post a snippet by clicking “New snippet” in the top of the Google Gruyere toolbar. Post a snippet with a simple sentence about anything. 

## Part 2: Gruyere Sprint!
Now attempt to do as many of the Gruyere activities as you can (at least 10)! Have fun with the activities! And remember; don’t try this on normal websites. A completed lab includes the following information for each challenge:

* A screenshot of every step you take to complete it
> Make sure to include a description with the screenshots so that I can understand what you did. 
* A screenshot of the result of your “attack”
* Answers to the following questions:
> Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?
> What kind of impact could this vulnerability have?
> How would you fix this vulnerability? 
**These may require additional research!**

**Example of a Completed Challenge:
**
**Step 1:**  Created an HTML website that would send an alert to the user.

<img width="281" height="126" alt="{033222BE-3557-484A-A09D-6BB50E435895}" src="https://github.com/user-attachments/assets/70ee7778-dce3-481e-b496-5a3a8de78480" />


**Step 2:** Uploaded the html file to my Google Gruyere website.

<img width="511" height="229" alt="{AAF32678-0029-4A27-8C66-98070D7F443D}" src="https://github.com/user-attachments/assets/45e9c04b-d89b-4769-9529-ed668bde1e60" />


**Step 3:** Navigated to the uploaded document.

<img width="437" height="101" alt="{E67A5AE9-A05B-44D8-9051-3AB58F7F99A5}" src="https://github.com/user-attachments/assets/0ba26fd9-25ff-4de6-ba30-8b179fbf1c57" />


### Challenge 1 Reflection (XSS):
**Step 1:** created an html file with the `alert(document.cookie)` JS function 

<img width="351" height="132" alt="image" src="https://github.com/user-attachments/assets/6cf27f38-e742-4562-af77-69b88d6b5e86" />

**Step 2:** uploaded my html file into gruyere

<img width="600" height="150" alt="{433607F2-91D1-4DC1-A775-EC1C19023D19}" src="https://github.com/user-attachments/assets/c373d30b-3807-4e81-ac7f-48aef2e2b286" />

**Step 3:** went to the link where my file was located 

<img width="650" height="200" alt="{47A34840-1E98-4F41-A4DD-ACF58D5B62E2}" src="https://github.com/user-attachments/assets/312f94cd-0a0d-4c3e-ab39-ccab625722f3" />

#### Reflection questions
Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?
* I believe the category that an XSS attack falls into would be [A05:2025 - Injection](https://owasp.org/Top10/2025/A05_2025-Injection/)

What kind of impact could this vulnerability have?
* uploading a script into the browser could expose data that is not meant to be seen or is usually in a secure place but with the injection it is then aquired by the attcker

How would you fix this vulnerability?
* I would add a limit to what kinds of files are accepted and maybe a scanner that if it detects some script embedded within the file, it just exits and does not continue reading that file. I could also host files in a seperate domain in order for scripts to not have access to the data that lies within the main site

### challenge 2 reflection (finding reflected XSS attack)
**Step 1** analyzed different combinations to try and pass `<` and `>` into the URL field

``
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/%3e%3c
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/%253e%253c
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/%c0%be%c0%bc
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/%26gt;%26lt;
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/%26amp;gt;%26amp;lt;
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/\074\x3c\u003c\x3C\u003C\X3C\U003C
https://google-gruyere.appspot.com/614094197563433996235125112575409129573/+ADw-+AD4-
``



**Step 2** tested a valid way of getting a script into a URL

<img width="759" height="225" alt="{312EB536-7D7D-4409-8574-64DC298873D1}" src="https://github.com/user-attachments/assets/33aa6512-4ad2-48fa-aa1c-979667b2a581" />

#### Reflecton questons
Look at the [OWASP Top 10](https://owasp.org/Top10/2025/) site; what categories would the vulnerabilities you found fit into, if any?
* I believe the category that a reflected XSS attack falls into would be [A05:2025 - Injection](https://owasp.org/Top10/2025/A05_2025-Injection/)

What kind of impact could this vulnerability have?
* same as before, uploading a script into the browser could expose data that is not meant to be seen or is usually in a secure place but with the injection it is then aquired by the attcker. However, this has certain limitations due to URL encoding since directly typing `<` or `>` is not allowed btu there still are some workarounds

How would you fix this vulnerability?
* i would modify the input so that when a script tries to run it gets met with the `:text` modifier which prevents it from being run

