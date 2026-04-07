# Data Backups & Cloud Computing

## Backups
* first line of defense
* contain lost data, e-discovery, and can be used for recovery efforts after breaches and malware attacks

### Types of backups
#### Category 1:
This category is defined by the time delay between current and saved data
* Online
* Near-Line Backups
* Offline

#### Category 2: 
This category is defined by what data is saved
* Full backups
* Incremental Backups
* differential Backups

#### Category 3:
This category is defined by the location of where the backups are stored
* on-site storage
* off-site storage

#### Category 4
This category is defined by the extent of automation of the backups
* Highly automated
* scheduled and automated
* manual backups

### Incremental Vs Differential
<img width="728" height="408" alt="image" src="https://github.com/user-attachments/assets/efc5e62b-7516-4dec-a95a-a663985aae04" />

Backups ensure that a copy of data is always ready and accessible
Offline backups ensure online attacks have no loss
Off site backups can esnure data is still intact if an incident involving physical security exists

### Backup Testing
* ensures data integriyu
* assesses disaster readiness
* ID's any issues with the system like bottlenecks
* ensures compliance standards

### Raid Backups
**Redundant Array of Inexpensive Disks** 
Pros:
* Provides redundancy against hardware faluere
Cons
* No protection from ransomware, accidental deletion, and corruption

### Popular Tolerance Mechanisms
Electronic Vaulting
* automatically transmits data to a remote state ensuring an off site backup

Remote Journaling
* sending transaction logs to a remote site mostly used for databases in real time

Server mirroring
* maintains exact duplicate server keeping it in sync. if one fails we still have the other one

Server Clustering
* multiple servers absorbing a load. if one fails the other ones can take over the traffic

### Cloud infrastucture backup
* cloud infrastructure provides low cost easy to use backup options for any organizations to use
* Price continues to be competitive 
* offers backups, replication, and recovery options

### Backup strategies
these choices can rely on an array of factors like:
* systems in use
* criticality to business
* criticality to system function
* criticality to data stored
* tolerance for data loss
some organizations cannot afford to have any data losss like banks, reservations, and government portals

### 3,2,1 backup rule
* 3: copies of the data (including original data)
* 2: keep it in 2 different storage medias
* 1: of the copies should be sored off site

### Restoration strategies
Restoring from backups may not be the most effective if there is underlying issues with backup devices
* may not be enough time to complete backuo
* restoration strategies ensure backups are preforming properly and under the requirements

#### Metrics for measuring a disaster recovery plan
* Recovery Point Objective (RPO)
* Recovery Time Objective (RTO)
* Recovery Cost Objective (RCO)
* Mean Time To Faliure (MTTF)

### RPO and RTO
* maximum acceptable data a business can tolerate losing
* Ex. RPO = 15. therefore, the company can lose 15 minutes worth of data transactions without major concequences
* Maximum time core applications can be down without consequences
* RTO should Be low
* ex. RTO = 1 minute. therefore the company has 1 minute to get the system online before there are major effects on running their servers

### Concerns and best practices
**Security Concerns**:
* Encrypted backups
* veifying backups integrity
* protecting from physical threats
* understanding media shelf life
* missing a backup

**Best Practices**:
*Inventory backup media
* compliance + auditing
* well thought out policiy documentation
* Having set time frames for the backups and resoration as they can take a while to complete

### Cloud computing
* provisioned to use appliations, platforms, and infrastructure from a third party and not your hardware
* pay as you go
* usually cheaper than setting up your onw infrastructure
* great for test or dev environments
* great access from smartphones to actual hosts

**Cloud service models**: 
* software as a service (SaaS)
* Platform as a Service (PaaS)
* Infrastructure as a service (IaaS)

**Deployment Models**:
* Private cloud
* Public cloud
* Community cloud
* Hybrid cloud

### SaaS
* service whrre a software vendor is able to offer their solution to the masses
* microsoft office, google workplace, etc.
* oftern less expensive solution to servers and infrastructure 

### PaaS
* Allows organizations to rent, design, develop, and test platforms/software.
* usually at a reduced cost
* pay as you go
* google apps (docs, slides, sheets, etc.)

### IaaS
* IT infrastructure required by nearly all organizations
* IaaS transitions data center costs to a more affordable budget
* network is limited within an IaaS
* AWS, RackSpace, BlueVM, Digital OCean, Ravello

### Cloud Options
**Private Clouds**:
* Unique high security needs
* higher costs with hardware network and infrastructure
* more infrastructure needed for high availability

**Public Clouds**:
* Available to everyone
* Cheaper
* Good choice for startups
* Difficult to monitor because of high volume of consumers
* Harder to secure

**Community Clouds**:
*Belongsa to a specific community (Healthcare, gov,social services, etc.)
* managed by many organizations
* can be difficult to ensure proper info security

**Hybrid Clouds**:
* a mix of any of the previously mentioned clouds
* an org may use a private cloud for their internal documents but a community cloud for their front end/public facing apps

### Cloud security
cloud apps and data require lots of trust, privacy, and sercice level agreements (SLAs)
* Pathcing and hardening
* encryption
* logging & auditing
* Access controls 
* Internet facing apps
* account security is the biggest target for cloud attacks

