1. Perform the following steps to capture the DHCP traffic.
a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.

![1a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/a0e4aa27-c9be-4dca-95a0-db7201cd540a)

b) Start up the Wireshark packet sniffer. - Started...

c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.

![1c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/2453a000-0b63-40f2-8ca0-4a81a0262d59)


d.)Wait until the “ipconfig /renew” has terminated. Then enter the same command “ipconfig /renew” again 

-> "ipconfig/renew has been terminated and the same command has been rentered again.

e) When the second “ipconfig /renew” terminates, enter the command “ipconfig/release” to release the previously-allocated IP address to your computer.


![1e](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/44c099bd-68bf-41bc-b874-3390426ae8e2)


f.)Finally, enter “ipconfig /renew” to again be allocated an IP address for your computer.

->Ip address reallocated.


g) Stop Wireshark packet capture.


![1g](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/d6e7e5b1-9705-4f0b-901a-3a3785db6f9b)


2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.

a) Are DHCP messages sent over UDP or TCP?

![udp 2a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/b4698411-88b7-4cb3-92cf-c0958be98af0)


b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

From the below screenshot we can find out that the

-> For the DISCOVER and OFFER requests sent by the server the source port is 68 and destination port is 68.
-> For the REQ and ACK requests sent by the client , the source port is 68 and the destination port is 67.


![2b](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/d8665106-a08d-4618-ac03-6225a5761efc)



c) What is the link-layer (e.g., Ethernet) address of your host?

Link layer address means the data link layer which means the MAC address of the host. So the MAC address of the client/host is 00:08:74:4f:36:23.

![2c](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/80f2e30b-6e96-4d98-9ca0-71a48316fbce)


d) What values in the DHCP discover message differentiate this message from the DHCP request message?

The only difference between the DHCP Discover and Request are “DHCP Server Identifier and DHCP message type”

![2d](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/6a423ea9-480e-4afa-8422-3247f68a5a1e)

![2d2](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/18b3c7eb-91eb-44a9-ad48-79bb49974261)



e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

->The transaction ID in the first four packets is “0x3e5e0ce3”.
->The transaction ID in the second set of DHCP messages is “0x3a5d7d9”

![2e](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/3437c2d6-2832-48ad-ad90-345e042a70c0)


f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

->If IP address is not set until the end of the four message exchange , then 0.0.0.0 is used as the IP in the DHCP exchange.

->For Discover and Request , the source IP is 0.0.0.0 and dst IP is 255.255.255.255

->For Offer and ACK , the source IP is 172.17.18.2 and dst IP is 172.17.136.155

![2f](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/e84b3ddf-1223-4fb1-8959fa0064c2c5d1)




g) What is the IP address of your DHCP server?

The IP address of the DHCP server is 192.168.1.1


![2g](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/6f8cfa5b-aba1-494e-8a0e-999b9dbfb258)


h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

The DHCP offered address is 192.168.1.101

![2h](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/2765576e-6125-40ef-81f8-d4331027c40a)


i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

->There is no Relay agent in our experiment so the value for it is 0.0.0.0


![2i](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/94856055-9e3b-435e-845f-c87fafe0c014)


j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.

-> When the DHCP server is not present in our network and if it is present in some other LAN then the DHCP DISCOVER message is sent to the router 
   in its network. That router forwards the request packet to the network and it reaches the DHCP server in the other LAN network.



![2j](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/211a29b8-8770-4819-af5f-98070e9e94f0)


k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

->The server accepted the offered IP address. The client IP requested address is mentioned in the packet as shown below.


![2k](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/68a59d13-214b-4680-a676-2d40af0ee97b)


l) Explain the purpose of the lease time. How long is the lease time in your experiment?

->The lease time of the IP for an computer is 1 day.

![2l](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/631d26c7-0b79-4473-a08b-b4fb76ce0a7d)


m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

->The purpose of release message is to release the IP address assigned to the computer. The DHCP server doesn’t send an ACK receipt of client’s DHCP request.

->If the client’s DHCP message is lost then server might not know whether the client issued an release request or not . So the IP address assigned to the computer previously still remains the same.


n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets

->Cleared.Yes , we can see many ARP packets that were transferred in the pcap file since the server verifies whether the IP address which is to be allocated to the requested computer is used already by any other other computer or not.

![2n](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/ac587334-138a-4b8f-9a5d-561437c04e24)






