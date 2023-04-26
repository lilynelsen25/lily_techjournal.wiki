# Lab 9-1: Static Routing

**Objectives:** Understand the limitations of routers to identify networks that are not directly connected. Configure simple static routes to allow packets to cross multiple routers to a remote network.

**Summary:** Learning static routing with GUI.

**Troubleshooting:** N/A (which is surprising I thought I absolutely did something wrong)

***

# Lab Work

## Deliverables:

### Deliverable 1:

**Select PC0 and answer the following:*

1. What is the PC's IP address and Default Gateway?
> IP Address: 192.168.30.3

> Default Gateway: 192.168.30.1

2. Can you ping the Default Gateway?
> Yes

3. Can you ping PC1?
> Yes

4. Can you ping any other PC's (2-5)?
> No, it says the destination host is unreachable.

### Deliverable 2

On R3, based on what you have configured for R1 and R2, configure R3 with static routes.

![Picture1](https://user-images.githubusercontent.com/90794089/227321706-ad1a36e3-e985-4680-978b-64a08cfb15e6.png)

### Deliverable 3

Ping PC0 to PC3

![Picture2](https://user-images.githubusercontent.com/90794089/227321816-7f4855e0-726e-4037-9511-0b6939bde514.png)

#### Questions:

1. Imagine a larger internet network with 25 different network segments (subnets). What would the challenge be with using "static routes"? 
> You’d have to set up a lot of different networks to get it to work. Essentially, it is significantly less efficient. 
