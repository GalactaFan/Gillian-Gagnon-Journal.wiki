Gillian Lab 3-3


**Understand how ARP is used between hosts on a LAN:**

ARP is used between hosts on a LAN to match MAC addresses, allowing devices to connect to each other. It also helps determine a device’s MAC address if it isn’t already known. This ARP data is then stored in the cache.

**Recognize the basic flow of ARP:**

An ARP request starts by asking for data, such as an IP address. This information is then broadcast, usually receiving a reply. The device whose IP matches the request responds with its MAC address. Once this is done, the information is stored, and a communication link is established.

**Identify the role of broadcasts with ARP:**

The role of a broadcast is to determine a MAC address. The device that matches the requested IP responds, and the MAC address is then saved. This process enables communication between the devices.

**A brief (one sentence) summary describing what you did in the lab:** 

In LAB 3-3, I experimented with how ARP works and what it accomplishes. I filtered the data to view ARP traffic alone and learned what ARP actually shows, such as destination and source IP addresses, as well as the structure of an ARP packet.

**Any commands or instructions that you found useful and will need to use again in the future:**

The commands I found useful for this class were ip -s -s neigh flush all (which cleared the ARP cache), sudo (which allowed me to access sensitive tasks), ifconfig (which functioned similarly to ipconfig), and ping (which let me test connectivity with neighboring devices). These commands were all useful—some were a refresher, while others taught me more about ARP and how the command prompt works in different VMs.

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them:**

The only issue I ran into was that my display filter wouldn’t work, and for some reason, my ARP packets wouldn’t broadcast. I asked Prof. Lakysha for help, and she said it was likely an internal error rather than a misunderstanding on my part. I would show an image, but I didn’t take one.

**Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document:**

These questions have already been addressed. However, as usual, I’ll offer a substitute answer for this question. I found this lab much easier than the others, which was pleasantly surprising. I was actually able to apply a display filter without asking for help. It seems like I’m actually learning something.

**Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well:**

Again, to dump the ARP cache, one needs to run the command ip -s -s neigh flush all. This clears any data in the system, which forces the network to re-find any data it had stored.

**Optional, If you have administrator access to a Windows 10 system, can you figure out how to install wireshark, dump your arp cache, and capture the associated arp traffic to and from your default gateway?  You will likely need to do this in follow on networking classes or in the likely event that you get a Windows VM in near future:** 

As far as I know, I don’t have administrative access. However, this looks very much like what we did in the lab. I can at least explain how to dump the ARP cache again. It’s done with the command arp -a, or as we used in class, ip -s -s neigh flush all.


