## Overview
### Why do we need software security?
* Increased use of software, IoT, and web-based apps create a larger attack surface
* Many things can go wrong for programmers that use or access information relating to critical areas like in Aviation or medical fields. 
* updated security policies are necessary

## Countermeasures
### Basic overview
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/7ed8928a-b979-4ab0-a1b9-1df0d425a5fe" />

### In detail...
** Completeness of inputs** 
* ensures nothing important is missing
* rejects incomplete submissions

**Correctness of inputs**
* validates input such as data types
* ensures data is valid and safe
* e.g. a website cannot accept negative numbers for a birth date
* risks injection attacks, bypasses password auth, and issues with integrity like corrupted databases

**Completeness in Processing
* Ensures the system performed all the steps
* did they all get executed correctly?
* e.g. payroll systems might not correctly calculate salary as they dont process anything under 50 hours 
* can be fixed with logic checks, strict code, and audits

**Correctness in processing**
* missing this risks skipping over complete authentication of say credit card info when paying
* could lead to race conditions
* logic flaws can arise therefore leading to incorrect processing of data.

**Completeness of updates** 
* updates should be implemented wherever possible
* outdated software leads to wider knowledge of weak points and vulnerabilities
* can be fixed by ensuring areas get updates and patches frequently as well as consistency checks
* we dont want to update one feature all the time and let others get depreceated

**Correctness of updates**
* Ensures updates apply the correct values
* makes sure school databases dont accidentally update the wrong student grades
* implements fixes, removes known weak points, and keeps the data safe and relevant

**Data in storage**
* Ensures data remains accurate, unaltered, and consistent over time. 
* Make sure data is still safe within hard drives, server rooms, etc.

**Data in transmission**
* Ensures data was not lost or altered 
* If integrity is lost we risk loosing validity of data, records, files, etc. it can all become unreliable
* Checksums/Hashes can help preserve integrity 

### Web browsers, servers, & apps
Web client -> firewall -> www. -> firewall -> web server -> web app -> database -> OS

### Vulnerabilities in web applications
* Misconfiguration
* Invalid Inputs
* Not patching known vulnerabilities
* Permissions 
* Downloads
* LoginLogout issues

### Vulnerabilities in web browsers
* Bad configurations
* unnecessary or not trusted add-ons (extensions and such)
* pop ups like ads or icons preventing the user from using websites until they interact with it
* scripts
* malware/.exe can be run

### Vulnerabilities in web servers 
* default users/permissions not changed
* sample files/scripts not deleted
* default configs not changed
* directory permissions (defaults and bad set-ups) 
* no patches
* no firewall configs

## How a common web app/server attack looks like
* SQL, command injection
* buffer overflows
* session hijacking
* cookie poisoning
* password cracking
* cross site scripting

### SQL Injection Attacks
* used to understand database structure and contents
* getting data from a database
* adding/modifying/deleting data
* bypassing authentication
* executing commands remotely

Most web apps have a form for data entry and are associated with a database. SQL injection can be used to retrieve info from a database or update a consumer record. This takes place between the web app step and the database step when looking at  Web browsers, servers, & apps.

### Command injection attacks
An unsanitized input field allows for user data to enter into the system shell along with a legitimate prompt. some examples include: 
* pinging 168.12.0.28 ** dir which lists all directory contents
* pinging 168.12.0.28; cat /etc/password can list the contents of the password file for the system's account

### Stack buffer overflow attacks
when an application writes more data to a memory location than what it can hold, it will overlap data into the next adjacent memory space. attackers can intentionally flood certain memory addresses in order to cause denial of service or attempt to disrupt a company's data storage systems

### Cross site scripting (XSS) 
when inputs are not validated, attackers can embed a script into an input field. This can then be stored by the server and passed to another user that then has it execute within their browser
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/4403e44d-bc46-4699-b4b8-c31564e57028" />

Since javascript was created in 14 days and its primary focus was to provide interactive web functionality, security was not a concern at the time of implementation. this allows for many weakpoints to be exploited. Popups are a simple functionality of JS and can easily be used to trick users or display fake information making it seem real

### Cookies
* Small files stored to maintain data such as website preferences, where you have been within a domain, etc.
* now widely used for advertising purposes
* many websites cannot run without essential cookies (non-advertising)
* web apps would be more secure without JS and cookies but people would not want that

Preventing cookie attacks can be done by validating all inputs such as memory bounds, accetable values, ect. we can aslo configure web apps appropiately to only store the data needed in a secure location, we need to keep constant updates and patches from web, app, and database servers, browsers, etc. and most importantly is to not save credentials in a web browser as well as logging out when we are done

### Authentication and encryption 
To further protect data, we can take steps to ensure th esite we connect to si legitimate and data is not readable by people who should not be able to see it
**How do we achieve this?** Digital certificates and TLS (HTTPS)



