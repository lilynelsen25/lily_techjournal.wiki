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