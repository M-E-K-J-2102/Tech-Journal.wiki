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

