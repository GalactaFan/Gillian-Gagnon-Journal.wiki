**LAB 2-2, Gillian Gagnon:**

Understand the role of MAC addresses in LAN communication: 

The role of a MAC address is to act as an identifier, preventing issues and confusion on a Local Area Network. It ensures that anything needing to be sent to that MAC address is actually delivered and not lost in transit.

Observe ARP communication:

In looking at Wireshark, ARP appears to me as a way for a computer to send a request. It's a method for discovering something like a MAC address. It also helps map an IP address to a physical device. Here is an image showing how ARP was implemented in Wireshark during my lab:

![Screenshot 2025-01-24 114649savvvvvvvee](https://github.com/user-attachments/assets/14a04e63-f33b-464f-a435-f8d3556a347e)

Introduce basic features of Wireshark and traffic analysis:

In translating this into a question, I observed how Wireshark displays the details of a network. It shows how packets travel, revealing how networks behave and the interactions between each network, which can’t be shown in a command prompt. I was able to see what happens when I ping someone, rather than just seeing the end result.

What is a MAC address and what are its components:

A MAC address is a 12-digit hexadecimal number that identifies every device on a network. The components of a MAC address are its NIC and its OUI. The first 24 bits represent the OUI, and the last 24 bits represent the NIC. It can be written using numbers from 0-9 or letters from A-F.

How to get a MAC address: 

To find a MAC address, the easiest way is to use the command ipconfig /all in the command prompt. The MAC address itself is located on the NIC and is assigned during manufacturing.

What is Wireshark and how to use it: 

Wireshark is a program that shows the user the details of a network connection, such as any traffic a device encounters or connection status. Anyone can use it, and most devices are compatible with it and can run it.
 
How to find a protocol in Wireshark:

A user can find a protocol in Wireshark by using the filter and searching for that protocol. For example, typing "ICMP" in the filter will display all ICMP traffic.

A brief (one sentence) summary describing what you did in the lab: 

In Lab 2-2, I explored Wireshark and how it helped identify certain addresses while also examining network traffic; whenever I pinged something, I could see the replies from the device, the path the ping took, the roundtrip time, and the data within each packet.

Any commands or instructions that you found useful and will need to use again in the future: 

The only real command I used was ping, which I've defined multiple times, but: Ping is a command that checks if a server is responding and verifies that an IP address is active and reachable. One instruction I found useful was the tip about filters. Being able to search for the command I want in Wireshark is extremely helpful compared to blindly searching for it. When meeting with Professor Lakysha, I also found it helpful to learn about ARP and how it works with IP addresses to assist in finding a MAC address, and so on.

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them:

I ran into multiple issues, but most of them were resolved when talking to my professor. However, I'm not entirely certain if I got the entire lab correct. I’m still struggling to understand if MAC addresses are the same as the MAC NIC address, but I’m assuming they are, based on what I’ve learned. I suppose that uncertainty will linger until I ask the question directly.

Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document: 

I have already answered specific questions, which included how to get a MAC address. They are posted above. Overall, I found this LAB much harder than the first, but I suppose that simply means I need to learn Wire Shark better. 
