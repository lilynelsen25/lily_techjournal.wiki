# Cloud Computing & Data Backups

## Types of Backup:

### Category 1: 

Based on time delay between current data and the data on the backups.

* **Online Backups** – taken in real-time & provide for high availability.
* Server Mirroring & Remote Journaling providing high redundancy.
* **Near-Line Backups** – taken at near real time, but are not real time backups such as electronic vaulting.
* **Offline Backups** – most common form of backup. Backups are dumped to tape or external disks. Sometimes backups are considered offline when the backups are scheduled to systems while no transactions are taking place. Captures a point in time for reference or known good state

### Category 2: 

Based on what goes into the Backup.

* **Full Backups** –  Everything gets backed up regardless of the date last modified or when the last backup was completed.
* **Incremental Backups** – only items that have been modified since the last backup, full or incremental.
* **Differential Backups** – only items that have changed since the last. Full backup was completed.

### Category 3: 

Based on storage of backups:

* **On-site storage** – backups are stored on site with data that was backed up. 
* **Off-site storage** – Alternate location, may or may not be owned by the business. 
* Common offsite storage locations include data vaults, or co-location facilities

### Category 4: 

* Based on extent of automation of backups
* **Highly Automated backups** – facilitated through online methods of backup, such as RAID levels 1,15, and 51, and Server Mirroring
* RAID  Redundant Array of Inexpensive Disks: Data stored on array of disks in various RAID Levels
* Scheduled and automated backups - using mechanisms such as tape libraries and network storage devices
* **Manual backups** – Manually specified by calendar

## RAID (Redundant Array of Inexpensive Disks):

![Picture4](https://user-images.githubusercontent.com/90794089/234739802-843e410b-bfff-48c0-94f4-29f357b86691.png)

![Picture5](https://user-images.githubusercontent.com/90794089/234739886-22df68eb-c862-4bda-81ab-324b51bed661.png)

**Other Popular Tolerance Mechanisms:**

* **Electronic Vaulting** – data transferred to an alternative system, usually at offsite location via batch job.
* Remote Journaling – similar to Electronic Vaulting except is completed online & in real time so remote systems can take over in event of failure.
* Requires high speed link
* **Server Mirroring** – Similar to mirror disks, but now for entire servers. 
* Requires high speed link between primary and secondary server.

## Cloud Infrastructure in Backup Strategy:

* Cloud infrastructure provides easy to utilize, low-cost backup options for organizations of all sizes.
* Cost of infrastructure is low and pricing continues to get more and more competitive as new players enter the market.
* Cloud Infrastructure can offer backup, as well as Automatic Replication and Disaster Recovery options.

### Database Backups

* Most database systems have provisions for various backup options
* Some allow for cold (offline) or hot (online) backup methods.
* Each type of backup has its own pros and cons
* Tip: Backing up the database and its stored data, not regular files or profiles like earlier
* And test, test, test

**Backup Strategies Based On:** Systems in use, Criticality to business, Criticality to system function, Criticality of data stored, Tolerance for data loss

## Restoration Strategies:

* Restoring from backups may not be effective if there are issues with backup devices.
* Or not enough time allotted to complete the backup!
* Restoration Strategies are important for checking and ensuring backups are performing to organizational requirements.
* Read: Compliance & Auditing
* IF IT'S NOT TESTED IT DOESN’T WORK

## The Cloud:

* Provisioned to use applications, platforms, & infrastructure from a third party, and not your hardware.
* Cloud platforms may be accessed through browsers, smart phones, tablets, & hosts.
* Most cloud platforms are pay-as-you-go, or pay for what you use.
* Usually cheaper than standing up your own infrastructure to support the same operations.
* Great for testing and development, as well as production!

### Cloud Service Models

* Software as a Service (SaaS)
* Platform as a Service (PaaS)
* Infrastructure as a Service (IaaS)

## Four Deployment Models: 

**Private Cloud**
* Needs driven by unique high security needs
* Comes at high CAPEX investment in hardware, network infrastructure, & high bandwidth internet connections.
* Additional infrastructure needed to support high-availability via redundancy

**Public Cloud:**
* Available to everyone
* Cheapest option
* Cloud providers rely upon huge infrastructure it shares with consumers.
* Best for new orgs such as start-ups and smaller orgs
* Might not otherwise be able to afford such infrastructure and services.
* Because of multiple tenants using the same systems, it is often time difficult for public cloud providers to monitor consumers and therefore more difficult to assure high security

**Community Cloud **
* Orgs belonging to particular community
* Healthcare, government, social services
* Maybe managed by one or more participating orgs in
* Community, or by 3rd party agency.
* Collaborative effort of the cloud helps spread costs across the entire community.
* However, due to the nature of the collaboration, it may be more challenging to ensure information security.
* Cloud infrastructure is only as good as the orgs which directly provide and support it.

**Hybrid Cloud**

* You guessed it ... a mix of cloud deployment models
* Example: High security requirements and sensitive data may be deployed on Private cloud, while less important apps may use public cloud, and collaborative efforts may utilize Community Cloud

### Software as a Service (SaaS):

* Service whereby a software vendor is able to offer their software solution to the masses.
* Often, this model is less expensive for orgs when compared to requirements of standing up their own servers & infrastructure to support the same software in-house.
* Some examples of popular SaaS solutions are Salesforce.com, Zoho Office, justcloud.com, and Dropbox

### Platform as a Service (PaaS):

* Allows orgs to rent design, development, and testing platforms, software and utilities at significantly less cost and usually on a pay-as-you-go basis.
* Widely available, even to orgs that may not have been able to afford them previously.
* Most popular example: Google's Apps.

### Infrastructure as a Service (IaaS):

* IT infrastructure required by nearly all orgs, and usually requires significant investment
* Data Centers are the heart of many orgs where servers, storage, virtualization, and applications live.
* IaaS transitions data center costs to more affordable budget
* Consumers of IaaS usually have limited control over networking in IaaS environments.
* Examples: AWS, RackSpace, BlueVM, Digital Ocean, Ravello

## Cloud Security:

* Compliance, lack of segregation of duties, complexity of the cloud computing system, shared multi-tenant environment, internet facing applications
* Cloud apps and data have a lot of trust, faith, privacy and Service Level Agreements (SLAs)
* Usual issues: vulnerabilities, patching and hardening, encryption, logging and auditing, access control, physical security