1.    **DHCP Discover:**
         DHCP Discover is the initial broadcast packet sent by a client to locate DHCP servers on the network.
         The client sends out a DHCP Discover packet containing its MAC address and requests an IP address.
         In Wireshark, you would see packets with the DHCP Discover message type in the "bootp" protocol.

2.   **DHCP Offer:**
         DHCP Offer is a response packet sent by a DHCP server to a DHCP Discover message from a client.
         The DHCP server offers an available IP address to the client along with other configuration parameters.
         In Wireshark, you would see packets with the DHCP Offer message type in the "bootp" protocol.

3.    **DHCP Request:**
         DHCP Request is the packet sent by the client acknowledging the offered IP address from the DHCP server.
         This packet confirms the IP address lease and other configuration parameters offered by the server.
         In Wireshark, you would see packets with the DHCP Request message type in the "bootp" protocol.

To explore these packets in Wireshark, you would need to capture network traffic while a DHCP transaction is occurring. Once you have captured the packets, you can filter them by DHCP message type (e.g., DHCP Discover, DHCP Offer, DHCP Request) to analyze the specific packets related to each stage of the DHCP process. You can examine the details of each packet to understand the DHCP options exchanged between the client and server, including IP addresses, subnet masks, default gateways, DNS servers, lease durations, and more.