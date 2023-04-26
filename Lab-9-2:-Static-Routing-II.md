# Lab 9-2: Static Routing

**Objectives:** Observe the need for routing tables when interconnecting multiple networks across multiple routers. Understand the components that  must be included in a routing table entry. Use static route entries to configure routing tables when connecting two or more routers.

**Summary:** Learned more in depth about static routing.

**Problems & Troubleshooting:** N/A

***

# Lab Work

## Deliverables:

### Deliverable 1:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ba1a96fd-7fff-d7ca-e03f-62bee4728a40"><p dir="ltr" style="line-height:1.62;background-color:#ffffff;margin-top:0pt;margin-bottom:9pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">

Name: | #Hosts Needed | CIDR | Subnet Mask: | Network Address: | Lowest: | Highest: | Broadcast:
-- | -- | -- | -- | -- | -- | -- | --
SalesWest | 300 | /23 | 255.255.254.0 | 154.103.16.0 | 154.103.16.1 | 154.103.17.254 | 154.103.17.255
FinanceWest | 200 | /24 | 255.255.255.0 | 154.103.18.0 | 154.103.18.1 | 154.103.18.254 | 154.103.18.255
SalesEast | 100 | /25 | 255.255.255.128 | 154.103.19.0 | 154.103.19.1 | 154.103.19.127 | 154.103.19.128
FinanceEast | 50 | /26 | 255.255.255.192 | 154.103.19.129 | 154.103.19.130 | 154.103.19.192 | 154.103.19.193
EAST-WEST | Linked | /21 | 255.255.248.0 | 154.103.19.194 | 154.103.19.195 | 154.103.19.196 |  

</div></b><!--EndFragment-->
</body>
</html>