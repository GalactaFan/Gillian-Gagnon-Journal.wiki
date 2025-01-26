Understand the role of MAC addresses in LAN communication: The role of MAC is to act as a identifer, which prevents issues and confusion on a Local Area Network. It makes sure anything needing to be sent to that MAc is actually sent, and not lost in trasnsit. 

Observe ARP communication: In looking at wireshark, Arp, appears to me, as a way for a computer to send a request. It's a way for something like a mac adress to be discovered. It also helps connect an IP to a physical device. Here is an image showing how ARP was being implimented in wireshark during my LAB: 

![Screenshot 2025-01-24 114649savvvvvvvee](https://github.com/user-attachments/assets/14a04e63-f33b-464f-a435-f8d3556a347e)

Introduce basic features of Wireshark and traffic analysis: In tranlating this into a question, I observed how wire shark desplayis the details of a network. It shows how pakcets travel, showing how network's behave, and the intimates to each netwrok, which cant be shown in a command prompt. I was witness to what happened when I pinged someone, instead of just seeing the end result. 

What is a MAC address and what are its components: A mac adress is 12 didgit hexidecimal number that indetifies every device on a network. The componets of a MAC are its NIC, and its OUI. The first 24 bits are the OUI, and the last 24 are the NIC. It can be written with numbers from 0-9, or letters from A-F. 

How to get a MAC address: To find a mac adress, the easiest way is to look up all/config in the command prompt. The mac adress itself is found on a NIC. Its assigned during manufacturing. 

What is Wireshark and how to use it: Wireshark is a program that shows the user the intimates of a netwrok connection, such as any traffic a device enocunters, or connection ensurnace. ANyone can use it, and most devices accept it and can run it. 
 
How to find a protocol in Wireshark: A user can find a protocol in wireshark by using the filter and searching for that protocol. An example would be typing in ICMP.

A brief (one sentence) summary describing what you did in the lab: In lab 2-2, I explored WireShark and how it helped find certain adresses, while also examing network traffic. Whenever I pinged something, I would see the replies of the device I was pinging, and where the ping was sent. It also showed me  how long each roundtrip took, and the data within each packet. 

Any commands or instructions that you found useful and will need to use again in the future: The only real command I used was ping, which I've defined multiple times, but: Ping is a command that checks if a server is responding, and makes sure a IP adress is active and can be reached. A instuction I found useful was the tidbit about filters. BEing able to serach what command I want on wireshark is extremly helpful compared to simply blindly searching for it. When having a meeting with Porfessor Lakysha, I also found it helpful to learn what ARP's are, and how they work with IP adress to assist the user in finding a MAC adress, and so forth. 

Any problems you ran into during the lab, and what troubleshooting steps you took to fix them: I ran into multoiple issues, but most of these issues were figured out when talking to my professor. However, I'm not entirelybcertain if I git the entire LAB correct. I am stil strugglinbg to understand if MAC adresses are the same as the MAC NIC adress, but Im assuming they would be, based on what I've learned. I suppose that uncertanity will still linger until I ask the wuestion directly. 

Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document: I have already answered specifc questions, which included how to get a mac adress. They are posted above. Overall, I found this LAB much harder than the first, But i suppose that just means I need to learn Wire Shark better. 
