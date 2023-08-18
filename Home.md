PROCEDURE -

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


![2e](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/4042b2eb-0fc6-4afc-914c-655bf3a8c58a)


g) What is the IP address of your DHCP server?

The IP address of the DHCP server is 192.168.1.1


![2g](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/6f8cfa5b-aba1-494e-8a0e-999b9dbfb258)


