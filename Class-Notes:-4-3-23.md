# Virtual Private Networks (VPNs)

**How do we protect our data while traversing WAN?** Two main ways for organizations to connect their networks with outside partners/vendors and internal but remote staff:

Dedicated Leased Lines
* Non-shared, physically private WAN connections. 
* Expensive + Limited

Shared network bandwidth with existing lines

## Virtual Private Networks (VPNs)

> Creates a “virtual” tunnel connection routed through Internet from company’s trusted network to the remote office/workstation
* Send data via public network which emulates a private link between the two parties or two networks 

![Picture2](https://user-images.githubusercontent.com/90794089/234723959-419ab1be-2654-4067-a6e2-4f13c95958d1.png)

## The CIA of VPNs:

* VPNs encrypt data before passing it through the tunnel to ensure confidentiality (anonymity) 
* You could argue for integrity and authenticity: maintained before the creation of tunnel, and internet outages

[What is VPN? How It Works, Types of VPN](https://www.kaspersky.com/resource-center/definitions/what-is-a-vpn#:~:text=How%20does%20a%20VPN%20work,the%20source%20of%20your%20data): “A VPN hides your IP address by letting the network redirect it through a specially configured remote server run by a VPN host. This means that if you surf online with a VPN, the VPN server becomes the source of your data.”

“[Here’s what happens in a VPN tunnel](https://clearvpn.com/blog/what-is-vpn-tunnel/):
1. Data is encrypted before it leaves your device.
2. The encrypted data packet goes through the VPN server.
3. The VPN server hides your IP address and replaces it with a new one.
4. Encrypted data travels from the VPN server to the destination. 
5. Data is then decrypted when it reaches the web server. 
6. The process repeats when the web server sends data to your device."

Two main points of VPNs: **Encryption and IP Masking**

### Advantages of VPNs

* Cost Savings, Seamless Integration, Secure Remote Access, Extranet Connections, Low Maintenance
* Supports Remote access (host-to-site) and site-to-to (intranet and extranet) 

## Remote Access VPN: 

* Connection between a user and the LAN, thus, Host-to-Site
* Remote employees, once they connect to the internet, use their VPN client to connect to corporate LAN
* VPN client first connects to the VPN gateway server whichauthenticates
* Creates "virtual" tunnel between remote host and gateway
* Channel becomes secured
* Remote host can connect to any allowed resource in trusted LAN

![Picture3](https://user-images.githubusercontent.com/90794089/234724481-8d514fd0-1111-4710-8d60-c7b6aee9f641.png)

## Site-to-Site VPN:

Connects one LAN to another LAN over Internet
* Tunnel created between two VPN gateways
* Remote hosts will not have any VPN clients, but send normal traffic through VPN gateways
* VPN gateways are responsible for authentication network traffic encryption and integrity
* Once VPN gateway receives encrypted data: it strips headers, decrypts content, then relays unencrypted data toward target host inside trusted LAN

![Picture4](https://user-images.githubusercontent.com/90794089/234724544-034757dc-b90a-4474-b3de-5001e29ba303.png)

### Two Types

* **Intranet-based:** Creates “single internal LAN” within an org via actual different locations + LANs using VPNs
* **Extranet-based:** Multiple orgs create additional, but limited network access between themselves to share certain resources + access

## VPNs and Firewalls Relationship:

* VPN Firewall ensures that malicious intentions are impeded and only authentic traffic 
* VPN and Firewall can be deployed separately & normally VPN is deployed after FW
* First check of entry is firewall: FW provides proper policy & access check, then allows traffic to pass through VPN. Site-to-site VPNs are typically run through firewalls. 

### VPN Protocols:

VPN supports secured communication over public network: Each party should know how they securely communicate, how they encrypt data, and how they exchange decryption keys so that each party can transmit information securely. **VPN connection has two phases:**

1. Both parties establish secured connection by identifying themselves as genuine parties & exchanging keys to support data encryption/decryption, & data integrity
2. Data transfer happens with encrypted data, where only two parties know the keys

VPN Protocols should include: Tunneling, Data Authentication, Data Integrity, Data Encryption, Anti-replay services

> **Tunneling:** Encapsulation of one type of data packet within another data packet. A specific packet of one protocol is wrapped into another protocol, and then transmitted between a VPN client and VPN server
* Example: IP packet is wrapped around PPTP (VPN protocol) & transmitted  PPTP is tunneling VPN protocol
* PPTP protocol itself manages user authentication, data integrity, and data encryption/decryption
> **Data Authenticity and Integrity:** Data authentication guarantees authenticity of two parties communicating with each other. It authenticates that data is actually being received from a genuine/legit user who has sent the data. Integrity means that data received has not been modified during transmission (Data in transit).

> **Anti-Replay Services:** Services in which receiver device can reject duplicate packets or late arrival packets in order to protect against replay attacks

> **Network Data Encryption:** Implementation of VPN is based upon one of the following protocols: 

Site-to-Site | Remote Access
-- | --
Internet Protocol Security (IPSec) | Point to Point Transport Protocol (PPTP)
Generics Routing Encapsulation (GRE) | Layer Two Protocol (L2TP)
Multi-Protocol Label Switch (MPLS) | Cisco L2F
  | SSL/TLS

#### Point-to-Point Protocol (PPP)

* Designed for simple links which transport packets between two point-to-point links, popular with dial up internet
* These links provide full-duplex simultaneous bi-directional operation and delivered in order
* It is intended to provide a common solution for easy connection of a wide variety of hosts, bridges, and routers
* Layer 2 and initial designed for ISP to service dial-in lines
* Had to assign addresses between endpoints (home and ISP) as well as ensure internet service was being given to paying user by authentications them

![Picture1](https://user-images.githubusercontent.com/90794089/234736269-df9b17a3-4b9e-4e96-bdf1-5d1394929294.png)

**PPTP died** because Microsoft made its own proprietary version, it became popular but had too many vulnerabilities

**PPTP replaced by L2TP** 
* layer 2 tunneling protocol, an extension of PPP. L2TP tunnels and connects, it does not encrypt. To encrypt, add IPSec. The IPSec protocol suite manages authentication, encryption, and key management

## IPSEC 101: 

There are 2 main security protocols: 

> Authentication Header (AH): supports data integrity, authentication, and optional anti-replay services 
* Provides authentication of the origin and integrity of the datagram transported between two systems using special hashing algorithm and unique key known only to sender and receiver
* This key is exchanged during the initial phase of connection establishment and Security Association (SA) is established between the two devices to know how to perform the computation of the algorithm using unique key that has been exchanged during the initial phase, which none of the other systems can perform

In Transport Mode – Source IP not modified, & AH added after original IP header

In Tunnel Mode – New IPv4 header encapsulated in original IPv4 packet

![Picture2](https://user-images.githubusercontent.com/90794089/234736469-648c23ed-d532-485f-bd73-f19308426d36.png)

> Encapsulating Security Protocol (ESP): provides data confidentiality
* May be used alone or with AH
* Encryption algorithms are specified by the SA during negotiation phase
* ESP is designed for use with symmetric encryption algorithms: DES, 3DES, RC5, RC4, & AES
* ESP uses a shared key for encrypting and decrypting data, which is exchanged between the two parties

In Transport Mode – IP payload is encrypted and the original headers are left intact

In Tunnel Mode –, Entire original IP datagram is encrypted. However, new IP header is not included in the auth mechanism

![Picture3](https://user-images.githubusercontent.com/90794089/234736669-edcfa64d-fb2e-44cc-906e-fca1acc2d2db.png)