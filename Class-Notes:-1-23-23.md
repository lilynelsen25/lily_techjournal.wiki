# Cybersecurity Fundamentals

## _Everything is about Data!_

**CIA Triangle:** Confidentiality, Integrity, and Availability
> Confidentiality: Only those who should have access do

> Integrity: Data is what it should be, is not edited

> Availability: The data can be accessed by those with permissions

**Threats:** Cybercriminals, Nationstates, Terrorist Organizations, Hacktivists, Insiders
* Cybercriminals: Motivated by money
* Nationstates: Motivated by loyalty to country
* Terrorist Organizations: Motivated by destruction
* Hacktivists: Motivated by moral cause
* Insiders: Motivated by ignorance or vendetta - think logic bombs from fired employee

## Tactics used by these Threats (TTP):

* Phishing, social engineering, business email compromise (BEC) scams, botnets, password attacks, exploit kits, malware, ransomware, break-ins
> Phishing: Trying to get someone to click on a malicious link

> Social Engineering: Lies or tricks to gain sensitive information, generally in person, email, or phone call

> Botnets: Groups of ‘zombie’ computers that are used for DDOS attacks

> Password Attacks: Includes phishing, credential harvesting, etc

## Vulnerability & Risk Cycle

1. Risk **Identification**
2. Risk **Analysis**
3. Risk **Response**
4. Risk **Mitigation**
5. Risk **Reassessment**
6. Go back to #1- Risk Identification

## Common Attacks

* Malware, Phishing, MiTM, DoS (Denial of Service), SQL Inject, Cross-site Scripting (XSS), Zero Day, DNS Tunneling
> MiTM (Man in The Middle): Eavesdrops on your conversations/searches - for protection, run PtP VPN

> SQL Injection: SQL is a database entry software, if prompted for your name/password you can enter a SQL command instead to get extra information (if the SQL database is vulnerable)

## Cryptography and PKI (Public Key Infrastructure)

* Symmetric Encryption: Uses a “secret” key to both encrypt and decrypt messages. The problem is sharing the key on untrusted channel
* Asymmetric Encryption: Uses two keys. Either can encrypt, but the other must be used to decrypt
* Cryptography is the study of securing information through the use of algorithms and codes. There are two main types of encryption: symmetric and asymmetric


![Picture1](https://user-images.githubusercontent.com/90794089/234714415-a7b35d33-f7ac-4a8a-9699-dd70de0871f5.png)
![Picture2](https://user-images.githubusercontent.com/90794089/234714422-7a32366a-9c03-4474-9ae7-bdab8f976a46.png)

## Data Security

* Data at rest, data in transit, don’t ignore cloud storage (a bit of both)
* Identifying the risks associated with all three are different, but using encryptions is usually the best solution. 

![Picture3](https://user-images.githubusercontent.com/90794089/234714648-1444848b-5fd9-4c15-b59f-094c221f3515.png)