When it comes to deploying large Wi-SUN networks, a set of constraints become major issues, especially the network stability, the overall throughput and the reliability. This can partial be due to the fact that there is a single root for the mesh tree (RPL DAG root a.k.a. Border router). Introducing additional border router within a single network can avoid critical bottlenecks by balancing the load within the network.
There are several approaches to setup such a multi-border router system and all of them have different levels of complexity and limitations. Here is a non-exhaustive list of the constraints:
- synchronization between the BRs to maintain the RPL tree consistance. Every time there is a change in the DAG, the secondary border router must advertise the change to the master border router because there can only be one DAG root.
- integrity of the security. The BRs must share information about the nodes that are authenticated.
- seamless switching between on BR and another. The nodes should not "know" through which BR they are communicating.
- Reliable backhaul network (Ethernet, LTE, etc.) communication either on LAN or WAN.
- Redundancy of the border routers. If a BR fails, another can take over.

As Nanostack is the only current open-source network stack implementing the Wi-SUN standard, the multi-border router implementation has been performed using Mbed OS (Mbed CE should also be compatible).

After investigating Nanostack, the simplest way to forward Wi-SUN packets over the backhaul network is to intercept them between the MAC and PHY layers. This is due to the fact that there is no centralized way to do it at higher level within the stack. Ideally, the packets should be intercepted at between layer 3 (routing) and 2 (MAC) because we need the routing (RPL) information to be included, but MAC-specific information, such as FHSS, timings, etc. is not needed. The problem with doing so is that it implies to emulate a lot of state machines which can be quite complex to achieve. Emulating the PHY layer is much simpler because the data stream is centralized at one place and includes every information required (routing, security, etc.). Based on this analysis, the implementation consists of a Wi-SUN over Ethernet tunnel. The downside of this approach is that it does not address the redundancy issue. If the main border router fails, the whole network will lose its connection to the outside world.

The below diagram shows the architecture of the multi-border router system that is implemented within this repository.

![Multi-BR-1](https://github.com/user-attachments/assets/0af94d33-8815-468c-9711-a40ba467c356)

The system is composed of three type of devices:
- A real Wi-SUN border router which is called **Master Border Router (MBR)** which holds the DAG root, the whole DAG routing table, the authentication state of each node.
- One or multiple **Secondary Border Routers** or **Backbone Node (BBN)** which consists of a standard Wi-SUN Router node which has an additional service to bridge the Wi-SUN packets to the backhaul network. This way there is no need to share any information between the MBR and the BBN as the BBN is seen as a normal Wi-SUN router by the MBR.
- One or multiple standard **Wi-SUN router nodes (RN)**

The multi-border router system is managed using four components:
- An **MBR Discovery service** which is used by the BBNs to locate the MBR matching their Wi-SUN network name. If the MBR and all the BBNs are connected to the same LAN, this service is able to run in standalone mode using **Multicast DNS (mDNS)**. The MBR runs a server listening for mDNS request and replies to the BBNs which are running an mDNS client. Once this exchange is performed, both MBR and BBNs know their respective IP addresses.
- A **PHY interceptor** which is inserted in-between the MAC layer and the real PHY radio driver. Based on the destination MAC address, the interceptor chooses to preempt the packet to transmit it over the backhaul network instead of the RF network. It should also filter out the duplicate packets (e.g. the same broadcast packets which are sent N times over N channel due to FHSS) because it is not necessary to send them more than once. So this component performs a minimal packet analysis before forwarding or intercepting the packet. The PHY interceptor is also responsible to re-inject a packet received on the backhaul network into the MAC layer.
- A management service called **Wi-SUN Backhaul link service (WsBBLink)** which manages the discovery service, the PHY interceptor and more globally maintains the backhaul link and connection state. It is responsible to establish communication between a BBN and the MBR.
- An optional **WAN discovery server** which is only necessary when the MBR and the BBN are not on the same LAN. This implies that mDNS cannot be used. This server must maintain a list of all the MBR and BBNs, their IP addresses and their associated Wi-SUN network name.