# Observing LAN Activity
**Objectives:** Understand the role of MAC addresses in LAN communication. Observe ARP communication. Introduce basic features of Wireshark and traffic analysis

**Summary:** Learned how to read and analyze a WireShark packet capture.

**Problems & Troubleshooting:** Learning to read the actual packets was a challenge, but once I figured that out it was smooth sailing.

***

## Ping Default Gateway
**Default Gateway IP:** 172.16.250.250

## Default Gateway Inspection
1. Ping (Request)
![Picture1](https://user-images.githubusercontent.com/90794089/217068079-efb9243b-4bea-44ec-a199-4daccb2d692e.png)

2. Ping (Reply)
![Picture2](https://user-images.githubusercontent.com/90794089/217068371-b93b316e-9207-4853-a7a5-03ab6bb31299.png)

### Questions:
**What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?**

**MAC Address of Workstation NIC:** 4C-ED-FB-44-D1-7E

**MAC Address of Default Gateway Router:** 00-00-5E-00-01-18

## Observe Simple Capture

**Ping www..timeslive.co**
![Picture3](https://user-images.githubusercontent.com/90794089/217068947-79b844c0-a957-4410-947b-25e7ca17c79c.png)
![Picture4](https://user-images.githubusercontent.com/90794089/217069064-287b3329-36c7-4251-bdf9-3a4edfc790da.png)