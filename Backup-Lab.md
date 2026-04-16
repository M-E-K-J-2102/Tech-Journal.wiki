# Backups on Windows
**Deliverable 1**: 
What built-in backup features does Windows offer (File History, System Image, OneDrive sync)?
* Windows' centralized backup system
* Cloud based store (OOBE)
* Settings restore/sync 
What are the limitations of these solutions?
* syncing is not really a backup. if a file gets currupted, that same corrupted file can still get synced as if it is intended to be that way 
* windows backup system is also more of a mitigation tool rather than a concrete backup system. 
What types of data do these tools protect vs. what they miss?
* usually protects files, local data, and any preferences
* tend to miss full system backups and the precess is very tedious allowing for things to go wrong even while making a backup

**Deliverable 2**:
How does Time Machine compare to Windows backup solutions?
* time machine backs up files, settings, and apps. 
* it is more user friendly and uses point-in-time recovery
* has incremental snapshots
What are the storage requirements and limitations?
* requires external drive (usually more than 2–3 times system size recommended)
* uses incremental backups + deduplication
* automatically deletes oldest backups when full
* Local storage is vulnerable to theft, fire, and ransomware (if always connected)
* Requires Apple-compatible file systems

**Deliverable 3**: 
What are the advantages of open-source backup solutions?
* The code is publicly available which can be audited for vulnerabilities or backdoors
* it also has a stronger trust model than proprietary tools 
* Free to use as there are no license fees
Which tools offer the best balance of features and usability?
* the best tools often use a combination of encryption, checksums, and snapshot/versioning 
* they also include highly configurable settings like backup schedules and storage backends as well as being able to work across different OSs

**Deliverable 4**: 
What data is included in iOS backups (iCloud vs. iTunes/Finder)?
* app data, device settings, home screen/app organization, messages, photos, and health data
How much storage is required, and what are the costs?
* App data + local files
* average users need between 5-20 Gb
What happens to app data, photos, and messages?
* if icloud is turned off, the photos are also backed up which dramatically increases storage required
* Icloud is backed up unless app syncs to cloud separately
* fully backed up when its local

**Deliverable 5**: 
How does Android backup compare to iOS?
* apple has a much more standarized approach while android is highly fragmented and backups vary by manifacturer/app
* apple backs up finder/itunes/icloud while android backs up to google or device specific locations (xiaomi, samsung, etc.)
What data requires third-party backup solutions?
* Because Android is more open, many apps and data types are not fully covered by google when backing up
Are there any device-specific backup features (Samsung Cloud, etc.)?
* android relies heavily on this as different manufacturers use different tools/features
* samsung uses samsung cloud and smart switch
* google uses google one and google photos

**Deliverable 6**: 
<table>
  <thead>
    <tr>
      <th>Service</th>
      <th>Storage Capacity</th>
      <th>Cost</th>
      <th>Features</th>
      <th>Pros</th>
      <th>Cons</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Backblaze</td>
      <td>Unlimited (1 computer)</td>
      <td>~$9/month or ~$99/year</td>
      <td>Automatic continuous backup, Unlimited storage, External drive backup included, Encryption (in transit & at rest), Limited file versioning</td>
      <td>Very simple, set-and-forget, Unlimited storage, Fast recovery options</td>
      <td>Limited version history, Single device per license, Less customization/control</td>
    </tr>
    <tr>
      <td>IDrive</td>
      <td>5GB free; plans up to 5TB, 10TB+</td>
      <td>~$70/year for 5TB</td>
      <td>Backup multiple devices, File versioning, Snapshot-based backups, Encryption, Disk image backup support</td>
      <td>Multi-device support, Strong versioning with better ransomware recovery, Flexible backup options </td>
      <td>Storage caps, More complex interface, Slower initial backup</td>
    </tr>
  </tbody>
</table>

**Deliverable 7**:
What capacity do you need based on your data volume?
* depending on data volume and growth, we could use  500GB – 1TB (normal for students), 1TB – 2TB (best for photos and videos), or 2TB – 5TB+ (media, coding, and full system backups)
HDD vs. SSD: cost, speed, and reliability trade-offs
* HDD pros: Cheapest per GB, Large capacities (2TB–20TB common), and Good for long-term storage
* HDD cons: Slow, More fragile, Higher failure rate over time
* SSD Pros: Much faster (5–20x), More durable, Better for frequent backups and restores
* SSD cons: More expensive per GB
How often should external drives be replaced?
* HDD: every 3–5 years
* SSD: every 5–7 years

**Deliverable 8**: 
What are the advantages of NAS vs. external drives?
* NAS is accessible from any device on your network (or remotely)
* External drive must be physically connected
Cost analysis: DIY vs. pre-built NAS solutions
* Pre-Built: $500–$800 cost, easy setup, reliable suport, and built in software. However, it is more upfront cost and less customizable
* DIY: $400-$700 cost, fully customizable, and more powerful. However you need to know what you are doing, it is a maintenance burden, and there is no unified support
RAID configurations and their implications for redundancy
* RAID 0 (stripping) combines drives for speed but has no redundancy
* RAID 1 (Mirroring) Data is duplicated across drives, so if one fails, data will still be safe
* RAID 5 (Parity) Needs 3+ drives but balances storage, efficiency, and redundancy
* RAID 6 is a stronger version of RAID 5 capable of surviving with 2 drive faliures
Would a NAS solution work for your needs? Why or why not?
* It would work if You have multiple devices, lots of data (projects, media, backups), and if you want automatic backups as well as centralized storage

**Deliverable 9**:
Do you currently use a password manager? If so, which one?
* I use browser built in options for sites i dont really care about or have little to secure (also if it is not a password im using for other important things
Is your password manager itself backed up? How would you recover it?
* Firefox stores passwords locally in an encrypted database. Sync uses encryption in transit and at rest which means that the data is not stored as plain text and it requires account access

**Deliverable 10**: 
Which accounts currently have MFA enabled?
* Almost all of my accounts have MFA enabled especially my google and banking accounts where more sensitive/important information is stored
What MFA method do you use (SMS, authenticator app, hardware key)?
* I use auth app and SMS as well as email confirmation codes. instead of just having a single mfa validator, i try having multiple even for the same platform
Do you have backup MFA codes stored securely?
* I do not, all the codes i use are temporary and get disabled within 5 minutes

**Deliverable 11**: 
What are 3-2-1 backups?
* 3 copies of data, 2 different storage types, 1 backup offsite
Why is each component important?
* it is important since we have 3 copies. one of them is the working copy and the other two are backups and one of them is offsite and the other is in a different kind of storage. this ensures a lot more redundancy than if we only had 3 copies stored in the same place or just one offsite backup
What are modern variations (3-2-1-1-0 rule)?
* This is the updated cybersecurity standard used in enterprise environments
* 3 Copies of Data, 2 Different Media Types, 1 Offsite Copy, 1 Offline or Immutable Copy, 0 Errors.
* this version helps protect against ransomware and disasters.

**Deliverable 12**: 
<table>
  <thead>
    <tr>
      <th>Data Category</th>
      <th>Examples</th>
      <th>Criticality (High/Med/Low)</th>
      <th>Current Backup Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Personal Documents</td>
      <td>Tax returns, health records, transcripts, government records</td>
      <td>High</td>
      <td>Kept in secure filing cabinet and scanend on secure drive</td>
    </tr>
    <tr>
      <td>Schoolwork</td>
      <td>Labs, tech journal, assignments</td>
      <td>Medium/low</td>
      <td>Backed up in Google Drive/github/desktop/cloud</td>
    </tr>
    <tr>
      <td>Photos</td>
      <td>Personal photos, event images, screenshots</td>
      <td>Low</td>
      <td>Partially backed up to Google Photos/device storage</td>
    </tr>
    <tr>
      <td>Financial Data</td>
      <td>Bank statements, budgeting files, investment records, payment receipts</td>
      <td>High</td>
      <td>Stored locally and partially in Google Drive, not consistently versioned</td>
    </tr>
    <tr>
      <td>Creative Projects</td>
      <td>Code projects, design files, videos, portfolios</td>
      <td>Medium</td>
      <td>local device/GitHub/Google Drive</td>
    </tr>
    <tr>
      <td>System Configs</td>
      <td>OS settings, app preferences, Wi-Fi credentials, browser profiles</td>
      <td>Medium</td>
      <td>Not consistently backed up; partially covered by OS/cloud sync (Google account sync where enabled)</td>
    </tr>
  </tbody>
</table>

**Deliverable 13**:
Do you currently have a backup strategy? (Yes/No)
* Yes
What data do you back up?
* important personal documents, school work, finances, system configurations
How often do you back up?
* have different frequencies for backups depending on the criticality of the data
* schoolwork gets backed up the least 
* finances, healthcare, and other high importance documents get backed up much more frequently (at least monthly)
Where are backups stored?
* mostly in the cloud but also in a physical drive and filing cabinet
When was the last time you tested a restore?
* ive tested the auto backups for google, meta, and github as they have many options and preferences as to how i wish to continue with my backups.they seem to be in good shape and reliable
What data is NOT currently backed up?
* many of my pictures, chat history, and recent short-term projects/assignments
What would happen if your primary device failed today?
* (sadly it has) 
* it would set me back about a week or so as i would need to re-implement my computer settings, re-download the tools i need, and work from scratch on anything that may not have been saved (this one is usually not a big issue)
What would happen if your home was damaged (fire, flood, theft)?
* I would probably loose the original copies of many documents which i also have scanned and saved digitally
How long would it take to fully recover your data?
* it would be a lengthly process to claim some of my documents as stolen and needing to be issued new ones or replacement cards/ids etc. (in case they are stolen) probably would take several months
Are there single points of failure in your backup plan?
* data i dont have backed up on my computer would be the biggest issue as it would have the most immediate effect on my work. second to that would be losing physical copies which would not immediately affect me but it would mean having to carve a lot of time out of my days to go sit in office building queues

**Deliverable 14**:

### Backup Schedule
Real-time/continuous backup:
* Google drive assignments
* github projects
* photos on google photos
Daily backups:
* important personal files 
* Financial files (receipts, invoices, statements, etc.)
* Active assignments and projects not already on a platform
Weekly backups:
* Full Documents folder backup
* Creative projects (code/design/media)
* Export important system configs (if changed)
Monthly backups:
* Full system backup (snapshot basically)
* Archive of financial and personal records
* Offline backup copy (external drive unplugged after)

### Backup Locations (3-2-1 Rule Implementation)
Copy 1 (Primary): 
* Laptop/Desktop internal storage
* Used for all active work
Copy 2 (Local secondary): 
* External SSD (daily/weekly backups)
* External HDD (monthly backups, kept unplugged)
Copy 3 (Offsite/Cloud):
* Google Drive (documents, schoolwork)
* Google Photos (pictures and videos)
* GitHub (code projects)

### Tools and Services
Operating system backup:
* Windows File History as well as System Image Backup
Cloud backup service:
* Google Drive
* Google Photos
* GitHub
Local backup hardware:
* External SSD (for frequent backups)
* External HDD (for long-term/offline storage)
Mobile device backup:
* iCloud or Google Backup 
* Google Photos for media

### Data Protection by Category
#### Personal Documents (High):
* **Frequency:** Daily
* **Location:** Cloud and external SSD and even physical copies
* **Retention:** Indefinite

#### Schoolwork (Medium/Low):
* **Frequency:** Continuous
* **Location:** Google Drive as well as GitHub
* **Retention:** 1–2 years

#### Photos (Low → Medium):
* **Frequency:** Continuous
* **Location:** Google Photos and in an external HDD (monthly)
* **Retention:** Indefinite

#### Financial Data (High):
* **Frequency:** Weekly and also monthly archive
* **Location:** External SSD as well as cloud
* **Retention:** 7+ years

#### Creative Projects (Medium):
* **Frequency:** Daily (active), weekly backup
* **Location:** GitHub/cloud/external SSD
* **Retention:** Indefinite

#### System Configs (Medium):
* **Frequency:** Monthly
* **Location:** External HDD and cloud sync
* **Retention:** Last 3–5 versions

### Recovery Procedures
How would you recover from a failed hard drive?
* I would try replacing the hard drive and restore the data from external SSD or cloud backup
How would you recover from a ransomware attack?
* I would Disconnect the device as soon as possible, then wipe the system, and restore from an offline external HDD or cloud version history. Also, i would try to look at how they were able to get in and update my structure acoordingly
How would you recover from a lost/stolen device?
* I would lock accounts and revoke access, then restore data from cloud backup onto new device
What is your estimated Recovery Time Objective (RTO)?
* for Schoolwork the ideal would be under 1 day, documents and finances would be between 1-2 days, and for a full system 2-5 days would be good

### Testing and Maintenance Plan
How often will you test restores?
* I'll test monthly for file recovery (Google Drive/GitHub)
* I'll test quarterly for external drive restore
When will you review and update your backup strategy?
* Every 3–6 months
How will you verify backup integrity?
* Check version history in cloud services
* Open/test random backup files to ensure they aren't corrupted and still accessible
* Confirm backups are updating regularly


