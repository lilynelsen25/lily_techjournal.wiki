# Lab 1: Architecture

## Lab Notes:

* 10.0.17.0/24 = Your "WAN"
* 10.0.17.2/24 = Upstream Gateway
* 10.0.5.0/24 = Your LAN

* Make sure to run the firewall and the workspace VM at the same time. 

## The Lab

**Deliverable 1:** Screenshot showing a successful ping from fw01 to champlain.edu:  Select 8 to get a shell, and then execute the ping shown below.  Type exit to leave the command shell.

![Screenshot 2023-09-02 133032](https://github.com/lilynelsen25/lily_techjournal/assets/90794089/4f64caee-5525-4407-973a-875714f6c925)

**Deliverable 2:** On wks01, figure out how to invoke powershell and provide a screenshot similar to the one below showing the output of the following commands:  whoami, hostname, ping -n 1 google.com and ipconfig.

![Screenshot 2023-09-02 134204](https://github.com/lilynelsen25/lily_techjournal/assets/90794089/e5e19fcc-4564-4a65-bb68-2168531f954f)

**Deliverable 3:** Take a screenshot showing successful navigation from wks01 to champlain.edu using chrome.  Make sure to get the Virtual Machine Name banner.

![Screenshot 2023-09-02 134231](https://github.com/lilynelsen25/lily_techjournal/assets/90794089/c9f1515c-5bd9-4fd0-9150-33765409b498)

**Deliverable 4:** On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3.

![Screenshot 2023-09-02 134650](https://github.com/lilynelsen25/lily_techjournal/assets/90794089/6505b0a2-2656-4397-afdc-2ab1a1ac95ee)

**Deliverable 5:** Consider this lab.  What technical terms or steps were you unfamiliar with?  Provide at least 3 examples.

1. Default Gateway
   * Technical Definition: “A default gateway is a node in a computer network that enables connection to other networks. It allows devices on separate networks to communicate with one another.” (Speed and Walker)
   * The default gateway is a way for computers to communicate in different networks.
2. Administrative User
   * Technical Definition: “Administrative users have full or restricted access to the Security Groups application and to the Users application. Administrative users are responsible for implementing and maintaining security services, such as adding users, building profiles, or managing general site administration.” (IBM Documentation)
   * The highest permissions are given to an administrative user.
3. Network Adapter
   * Technical Definition: “Network adapters are one of the many pieces that connect us to the internet. They're usually an antenna or card built into your device, but can also be plug-in USB dongles or antennae that allow purely wired devices to receive data wirelessly.” (Bogna)

