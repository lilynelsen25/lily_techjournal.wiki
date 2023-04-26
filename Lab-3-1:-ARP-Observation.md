# Lab 3-1: ARP Observation
**Objectives:** Understand how ARP is used between hosts on a LAN. Recognize the basic flow of ARP. Identify the role of broadcasts with ARP.

**Summary:** Learned how ARP functions and observed said functions in real time.

**Problems & Troubleshooting:** N/A

***

# Lab Work

## Capture & Analyze an ARP Request

### Deliverable 1

Find the ARP broadcast that your computer used to find the gateway's MAC address. Provide a screenshot that shows the source and destination MAC address of this broadcast.

![Picture1](https://user-images.githubusercontent.com/90794089/234688510-bc5ab2b9-aaa9-4399-a2b0-bcccb9394d34.png)

### Deliverable 2

Find the ARP reply from the gateway back to your computer. Provide a screenshot that shows the ARP reply packet indicating the MAC address for your gateway.

![Picture2](https://user-images.githubusercontent.com/90794089/234688593-4f79586a-e8f6-4444-86da-b8e79a8b091f.png)

### Deliverable 3

What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?

**Sent:** Who has 172.16.250.250? Tell 172.16.250.139.
**Reply:** 172.16.250.250 is at 00:00:5e:00:01:18

### Deliverable 4

 Figure out how to create a display filter for ARP traffic only and provide a screenshot showing any ARP traffic related to your neighbor's system.

![Picture3](https://user-images.githubusercontent.com/90794089/234688821-d1c106ac-faf4-4139-ae86-bbf06a25ce6e.png)

### Deliverable 5

Using a drawing software (Paint will do).  Draw out the sequence of ARP requests and responses to and from your neighbor.  Take a picture of this with a mobile device and include it as part of your deliverable. 

![Picture4](https://user-images.githubusercontent.com/90794089/234688939-32121a2e-160a-4a67-b5a8-8e99bfb914f4.png)

I promise I'm a better artist than this.

### Deliverable 6:

This is important.  What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?

I see that it is requesting my IPV4 address rather than requesting 8.8.8.8; I can, however, tell the difference between the two MAC addresses for my device and Google's. 
