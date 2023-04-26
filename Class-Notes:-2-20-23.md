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
