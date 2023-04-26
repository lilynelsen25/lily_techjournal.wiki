# Access Control

## CIA

* C: Access to information by unauthorized persons
* I: Modification to information by unauthorized persons
* A: Destruction of information by unauthorized persons

**Authentication:** is verifying the identity of a user or a host that is accessing the system or network resource. The goal of authentication is also determining from where and how the resource is being accessed → are you who you say you are? 

**Authorization:** is permitting or restricting access to the information based on the type of users and their roles – employee, contractor, administrator, or manager. → which resources should someone have access to? 

### Methods for protecting data integrity:
* Checksums: MD5 or SHA-1 are common
* File integrity software checks
* Encryption → good for data in motion, can be used for data in place

## Different Types of Access Control: 
* Network access – also needs to be restricted, protected, and monitored.
* System Access – servers,  printers, or any other shared device on the network
* Data Access – accessing  and modifying files, documents, and databases. Data should be restricted, protected, and monitored.

### Layers:

> Access must first be granted by administrative policies
* Roles: Job/Authority

> Technical access next
* Passwords, biometrics, Encryption, Network Access, System Control.

> Physical Access
* Network segmentation, Perimeter Security, Fences, CCTV, drawbridges, moats, etc.

### Different Access Control Strategies:

> Discretionary Access Control (DAC)
* Owner’s discretion.
* They should grant permission to access, and exactly what they’re allowed to access.
* Most common model in Unix/Microsoft
* “Need to know”
* Access Control Lists

> Mandatory Access Control (MAC)
* Based on clearance levels → not about position
 
> Role-Based Access Control (RBAC)
* Roles and responsibilities of an individual working in the organization → best for high employee turnover

> Attribute Based Access Control (ABAC)
* Uses multiple attributes about user and information to create clearances → not as straightforward but can be dynamic & customizable → more sense in modern implementations 

### Implementation of Access Control: 

#### Access Control List (ACL)

* File System ACL
> Read, write, modify/execute - can apply to user, group or everyone - typically Unix/Linux

* Network ACL
> Filters out unnecessary traffic
> Less sophisticated than firewall/IDS (Intrusion Detection System)/IPS
> Configured on switches or routers to permit or deny (forward or drop) packets
> Network layer of TCP/IP model
> APT = Advanced Persistent Threat

## AAA: 

**Authentication, Authorization, Accounting**

_**Accounting:**_ measures user resources consumed, carried out by logging session statistics and usage information. Used for authorization control and capacity planning. 
* Uses protocols like RADIUS, TACACS+, or Kerberos to administer access control

### RADIUS: 

Remote Authentication Dial-in-User Service

* Protocol for enabling centralized AAA for network access 
* Supports authentication, authorization, and accounting for remote dial-in access, VPN access, DSL access, and other network access.
* The RADIUS protocol is described in RFC 2865 and RFC 2866.
* Client/server protocol. central RADIUS server authenticates Rclients which try to access the network and its resources. 
* RADIUS server maintains user profiles and server access information in a central database, thus providing better access control security. 
* Allows companies to set up and maintain policies that can be applied to each user and to track resource usage for billing and for recording network statistics.

### LDAP and AD:

* Application layer protocol that defines methods to access information
* Stores user information for authentication and authorization
* Stores roles for users
* Clients server model
* AD - Microsoft proprietary LDAP server

### IDAM (Identity and Access Management):

* Framework containing the processes, technologies and policies for managing digital identities and providing authentication and authorization controls to ensure data integrity. 
* Enables a single identity across organizations and partner networks.
* Helps organizations to protect resources from unauthorized access, and to comply with  security regulations. 
* Provides the right information to the right user at the right time.
* Composed of people, processes, and policies to manage user identity and access in an enterprise network.
* Classified into four major categories: authentication, authorization, user management, data management 
* Active Directory (AD), Single Sign-On (SSO), Password Manager, Security Token Services (STS), OAuth, and RBAC are technologies and are related to the implementation of IDAM solutions
