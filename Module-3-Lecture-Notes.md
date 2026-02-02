# Access Control 
## How does Access control work?
### 3 questions to keep in mind:
* How do we control access to computers?
* How do we control access to data?
* How do we control access to networks?
All these have different requirements, ways they can be implemented, and things they protect. A weakness in one is a weakness in all. 

### Access Control Examples
* Entering into a data center using a physical key, access code, biometrics, etc. 
* Prompt user with username and password for both accessing computing resources and accessing network remotely
* User denied access while attempting to access private files without proper permissions or while accessing personal details. 

### CIA & Access Control
Which part of the CIA do the following questions fall under:
* 1. User denied access while accessing business related details they are not authorized to view — **Confidentiality**
* 2. User prompted to provide username and password when accessing computing resources — **Confidentiality/Integrity**
* 3. User can enter data but not change it — **Integrity**
* 4. Entering into a server room/data center using a physical key — **CIA**

Different pieces of data have different access levels and employees/departments who should have access to it. 
 
Data owner
* this is the person who owns the data.

Data admin
* the person who maintains the storage of data and controls who has access to the data

Data architect
* designs the methods in which the data can be stored and accessed

vendors
* sell the data 

### Methods for protecting data integrity

checksum/hashing
* this runs a hashing algorithm (cryptographic fingerprint) such as shaw1, shaw256, mp5, etc. and what it does is that it checks the place it was sent and the destination so if they have not been tampered with, the hash will still be the same. 

setting alerts
* this allows us to get notified when a file is being accessed. this can be a daily summary of when the files were accessed, an instant notification for more important files, etc.

encryption
* This can be used as a last resort if attackers get past other methods as the files they will be trying to access wont be readable. All these access controls should be used together as good practice in order to provide the most amount of security


### Main components to access control

Network access
* Must be restricted, protected, and monitored

System access
* Servers, printers or other shared device on the network should be segmented and only people who need to use it should be the only ones with access to them

Data access
* Accessing and modifying files, documents and databases should be restricted to only those who need access to it as well as acting as if attackers are already in the system meaning we must monitor the data closely and see who is accessing it, for what purposes, and in the case that copies are being made or files are being shared, keeping track of who has the different documents

### Administrative access control
* This is the main driver for access control in the organization
* it is ensured through policies and procedures
* Requires appropriate and accurate description of roles and responsibilities
* separation of duties is crucial
* Various access control strategies support and strengthen this

### Access rights
* certain info must be read only so it can be seen but not changed
* some people may need to change or modify content
* others may need to create or delete files
* different policies (individual/group) can be used depending on the role/task that needs to be carried out
* more crucial/powerful privileges should be restricted as much as possible while still allowing people to carry out their tasks

### Technical Controls
* Passwords, Smart cards, encryption, network access, system access, single sign-on, etc.
all of these are used in different combinations in order to keep employees and attackers in check so nobody is accessing areas they shouldn't be accessing, keeping track of who was where, and keeping data secure from any malicious attempts at tampering 

### Physical Controls
Suppose we work for an IT service provider organization and we work for 2 competing banks. its crucial that the info form one bank is not accidentally or intentionally accessed by the personnel from the other bank. Network segregation is responsible from preventing things like these.

Perimeter security covers some interesting controls such as electric fences, microwave barriers, cctv, and sensor-based intrusion detection systems. (like guards, badges/IDs, and biometrics). these keep people out and data from leaving the premises

### Access Control Strategies
DAC
* Discretionary Access Control
* "You specifically (the data owner) get access to x systems"
* google docs: you create a doc and share with people
* file owners control their own permissions

MAC
* Mandatory Access Control
* level 7 employee cant access level 10 data
* users cant override and strict environment

RBAC
* Role Based Access Control
* scalable/common in corporate world
* based on job,role, or function
* great for group based functionalities

ABAC
* Attribute Based Access Control
* Uses context like who you are, device used, location, etc.
* anyone doing x thing within the company

### Implementation 
<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/52f1021d-5c2c-4c3c-8a14-84824e570b1c" />

<sup>commands for assigning access to users</sup>

This determines which users and processes are allowed access as well as changing file system permissions (in ACL) stemming from <u>R</u>ead, <u>W</u>rite, E<u>x</u>ecute (underlined characters correspond to the letter used in the command for each permission type).

#### Example
`drwxr-xr-x`

 **`d`** Indicates this is a **directory**
- **Owner (`rwx`)**
  - **`r`** = can list directory contents
  - **`w`** = can create/delete/rename files
  - **`X`** = can enter/access the directory
- **Group (`r-x`)**
  - **`r`** → can list contents
  - **`-`** → cannot modify
  - **`x`** → can access the directory
- **Others (`r-x`)**
  - **`r`** → can list contents
  - **`-`** → cannot modify
  - **`x`** → can access the directory

**Summary:** `drwxr-xr-x`
- **Owner:** full control of the directory  
- **Group:** read + access (no write)  
- **Others:** read + access (no write)
- **Numeric (octal) permission:** **`755`**

> **Note:**  
> - Without **execute (`x`)**, users cannot enter the directory  
> - Without **read (`r`)**, users cannot list its contents

### Network Access Control Lists (ACL)
* Acts as a network filter to filter out unwanted network traffic
* not as sophisticated as a firewall or other network security devices
* as simple as permitting or denying hosts inside the organization's network
* Normally configured on routers or switches
* when network packet arrives, router checks the ACL
* ACL is implemented at the network layer of TCP/IP

### AAA (Authentication, Authorization, Accounting
AAA is a framework for controlling access to computer resources enforcing policies, auditing usage, and providing the information necessary to bill for services.

#### Authentication
* Process of verifying the users by their profile 
* this includes names, passwords, phone numbers, digital signatures, and certificates

#### Authorization
* process of enforcing policies and access
* is implemented by checking time restrictions, resource access, restrictions, and multiple or single access
* ex: if you work a 9-5 job, nobody should be in the system at 10 PM

#### Accounting
* Measures resources users consume
* monitors this by amount of system time, data sent/received, logged usage info
* Uses protocols such as RADIU, TACACS+, and Kerberos

<img width="450" height="200" alt="image" src="https://github.com/user-attachments/assets/f4144698-dfc9-42ed-9fa3-adb101bb295e" />

<sup>diagram bringing all the aspects of IDAM together</sup>