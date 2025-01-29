Gillian Lab 3-3


**Understand how ARP is used between hosts on a LAN:**

ARP is used between hosts on a LAN by matching MAC addresses, allowing devices to connect to each other. It also helps the MAC adress be figured out if a device isnt already aware of it. This ARP data is then stored in the cache. 

**Recognize the basic flow of ARP:**

An ARP starts by requesting data, such as an IP adresss. THis info is then broadcasted, which receives a reply, (in most cases.) The device that replies, the one whos IP matched the request, replies with its MAC adress. Once this is accomplished, this info is stored, and then a link to communication is acheived. 

**Identify the role of broadcasts with ARP:**

THe role of a broadcat is to figure out a MAc adress. The device that matches the IP that was requested responds, or replies, and then the MAC adress is saved. Again, this is to accomplish communication between these devices. 

**A brief (one sentence) summary describing what you did in the lab:** In LAB 3-3, I experimed with how ARP worked, and what it accomplisuhed. I managed to filter how to look at arp alone, and I learned what ARp was actually showing me, such as destination and source ip address, along with what an ARP packet actually looks like. 

**Any commands or instructions that you found useful and will need to use again in the future:**

The commands I found useful for this class were ip -s -s neigh flush all, (which cleared arp chache), sudo, (which allowed me acsee to sensative tasks), if config, (qhich acted most like the same as ip config), and 

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them:**

**Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document:**

**Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well:**

**Optional, If you have administrator access to a Windows 10 system, can you figure out how to install wireshark, dump your arp cache, and capture the associated arp traffic to and from your default gateway?  You will likely need to do this in follow on networking classes or in the likely event that you get a Windows VM in near future:** 

As far as I know, I dont have adminsitartcion acess. However, this looks very much like what we did in the LAB. I can at least explain how to dump ARP cache. It is in the command arp-a, or as we used in class, ip -s -s neigh flush all. 


