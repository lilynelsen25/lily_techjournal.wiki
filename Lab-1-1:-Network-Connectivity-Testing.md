# Lab 1-1: Network Connectivity Testing
**Objectives:** Test simple network connectivity using common command-line tools like ping, tracert, and nslookup. Introduce concepts of IP addresses and hostnames.

**Summary:** Learned about the uses of the commands [ipconfig](https://github.com/lilynelsen25/lily_techjournal/wiki/ipconfig), [tracert](https://github.com/lilynelsen25/lily_techjournal/wiki/tracert), [ping](https://github.com/lilynelsen25/lily_techjournal/wiki/ping), and [nslookup](https://github.com/lilynelsen25/lily_techjournal/wiki/nslookup).

**Problems & Troubleshooting:** N/A

***

# Lab Work: Part 1

## Ethernet Adapter (ipconfig):

**IPV4 Address:** 172.16.250.139

**Subnet Mask:** 255.255.255.0

**Default Gateway:** 172.16.250.250

## ipconfig /all

**Physical Address (MAC Address):** 04-D4-C4-02-F4-FD

**DNS Servers:** 216.93.145.253, 216.93.145.247

## ping

![Picture1](https://user-images.githubusercontent.com/90794089/214137246-f80f5839-90db-4613-8a5a-a023a52a45fa.png)

![Picture2](https://user-images.githubusercontent.com/90794089/214137444-330b675c-2bea-4806-b79f-27ff808ff557.png)

![Picture3](https://user-images.githubusercontent.com/90794089/214137540-7284e009-13e6-4800-87b8-a8d91c2875cf.png)

***

# Lab Work: Part 2

## tracert

**Hop Number:** 13

**Names of Routers:**
1. 172.16.250.254
2. 112-0-0-10.champlain.edu [10.0.0.112]
3. 10.0.2.2
4. 204.13.40.101
5. 65-183-130-25-static.burlingtontelecom.net [65.183.130.25]
6. 15169-dc10.equinix.com [206.126.237.242]
7. 108.170.246.67
8. 142.251.49.187
9. 142.251.69.20
10. 142.251.69.0
11. 108.170.248.97
12. 142.251.53.151
13. lga34s40-in-f4.1e100.net [142.251.41.4]

## nslookup

**IP Addresses Assigned to bing.com:** 3

**Addresses Assigned to www.champlain.edu:** 1