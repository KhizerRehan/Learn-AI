



Q1: SSH connection faiure

Q1: Is Ansible is the only tool for network automation?

Q2: This Network/Topology is complete rabbit hole btu i want ot ask from internals POV

How much and to what extent we need to know

What happend under each OSI later ..... is this important to know in general from networking perspective or not ?
 Segment → Packet → Frame → Bits**




Networking Books:
- Computer Networking: A Top-Down Approach (Kurose & Ross)


TCP/IP: Book


OSI Model
ARP 

No need to understand headerts

Subnetting
 - How routinh decisoions are made
 - You can bend rules to make it work


Read Subnetting and Basic Rules


Multicast/unicast


- cumulus linux for networking



-----



Hunter Morgan
6:05 PM
a DevOps Engineers is never late, nor is he early, he arrives precisely when he means to...

Mischa van den Burg
6:05 PM
We're all good on recording 🙂

Jochen
6:05 PM
yes @Mischa

Jochen
6:12 PM
https://networkautomation.forum/autocon5

Jonathan B
6:13 PM
Is https://containerlab.dev/ a simulator?

Jonathan B
6:17 PM
...ok, its an Emulator rather than simulator through running actual images.

Garik Asplund
6:19 PM
yep, it's the new school way of modeling networks with IaC and in lightweight containers. Better than GUI and VMs like GNS3 and EVE-NG or CML if you're familiar with those

Conor Timms
6:23 PM
fractals?

James Richardson
6:23 PM
mandelbrot ?

Garik Asplund
6:23 PM
Mandelbrot

Antoine Richard
6:28 PM
networks and containers just make me think of a fractal system where everything repeats itself on a different layer



Collison Domain -> etherner work J45 cabels 

 - Devices can send packets and can collide
 
Broadcast Domain: 

 - Devices can send packets and all devices in the same broadcast domain will receive it


Vlan situation 
 - virtual lan / broadcast  and it can talks to different vlan through router or layer 3 switch 


 Database Vlan
 Storage Vlan


Router can firewal
 - Policy based routing
 

Router vs Switch
 - Router can route between different network and switch can only switch between same network

 irb - integrated routing and bridging
    - Layer 2 and Layer 3 in one device

bridge -> collision domain extender
 - Layer 2 device
 - can connect two different collision domain but same broadcast domain


 access port
  - accepts incoming traffic from end devices and puts them in a specific vlan 
  - adds vlan header to the frame and sends it to the switch
 chunking port
    - accepts incoming traffic from other switches and can carry multiple vlan traffic 
    - does not add vlan header to the frame and sends it to the switch
    - irb0 and irb1 are examples of chunking port
    - untagged traffic is also accepted on chunking port and it is treated as native vlan traffic
    - U can do polcy based routing on chunking port and it is called inter vlan routing


Vlan is good at spanning tree protocol and it is used to prevent loops in the network
 - Spanning tree protocol is used to prevent loops in the network and it works by blocking one of the redundant links in the network
 - Vlan is good at spanning tree protocol because it can create multiple broadcast domains and it can prevent loops in the network by blocking one of the redundant links in the network
