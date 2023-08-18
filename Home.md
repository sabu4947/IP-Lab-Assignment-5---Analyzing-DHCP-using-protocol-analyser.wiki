PROCEDURE -

2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.

a) Are DHCP messages sent over UDP or TCP?

![udp 2a](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/b4698411-88b7-4cb3-92cf-c0958be98af0)


b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

From the below screenshot we can find out that the

-> For the DISCOVER and OFFER requests sent by the server the source port is 68 and destination port is 68.
-> For the REQ and ACK requests sent by the client , the source port is 68 and the destination port is 67.


![2b](https://github.com/sabu4947/IP-Lab-Assignment-5---Analyzing-DHCP-using-protocol-analyser/assets/54542719/d8665106-a08d-4618-ac03-6225a5761efc)

