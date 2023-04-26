# Lab 9-2: Static Routing

**Objectives:** Observe the need for routing tables when interconnecting multiple networks across multiple routers. Understand the components that  must be included in a routing table entry. Use static route entries to configure routing tables when connecting two or more routers.

**Summary:** Learned more in depth about static routing.

**Problems & Troubleshooting:** N/A

***

# Lab Work

## Deliverables:

### Deliverable 1:

**Complete chart**

Name: | #Hosts Needed | CIDR | Subnet Mask: | Network Address: | Lowest: | Highest: | Broadcast:
-- | -- | -- | -- | -- | -- | -- | --
SalesWest | 300 | /23 | 255.255.254.0 | 154.103.16.0 | 154.103.16.1 | 154.103.17.254 | 154.103.17.255
FinanceWest | 200 | /24 | 255.255.255.0 | 154.103.18.0 | 154.103.18.1 | 154.103.18.254 | 154.103.18.255
SalesEast | 100 | /25 | 255.255.255.128 | 154.103.19.0 | 154.103.19.1 | 154.103.19.127 | 154.103.19.128
FinanceEast | 50 | /26 | 255.255.255.192 | 154.103.19.129 | 154.103.19.130 | 154.103.19.192 | 154.103.19.193
EAST-WEST | Linked | /21 | 255.255.248.0 | 154.103.19.194 | 154.103.19.195 | 154.103.19.196 |  

### Deliverable 2:

Completed Network Screen Capture.

![Picture1](https://user-images.githubusercontent.com/90794089/234697322-095b5c53-dab3-4940-9a0b-4bac46c3d68c.png)

### Deliverable 3:

Explain in your own words, (before you add static routes to routes)what is happening when SalesWest1 tries to ping SalesEast. This can be a simple list. Want to see if you know router communication and/or can reach to find an answer. 

Sales west -> Switch 0 -> West Router -> East Router -> Switch 2 -> Sales East

### Deliverable 4:

Screen capture of a successful ping between SalesWest1 and SalesEast.

![Picture2](https://user-images.githubusercontent.com/90794089/234697502-e2185970-d79d-4b7b-b732-07a4b79ad579.png)

### Deliverable 5:

![Picture3](https://user-images.githubusercontent.com/90794089/234697539-7e4b2116-7de9-44c9-84d2-a822bef77789.png)
