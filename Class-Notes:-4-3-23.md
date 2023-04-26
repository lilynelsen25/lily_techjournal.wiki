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