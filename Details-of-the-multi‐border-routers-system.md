When it comes to deploying large Wi-SUN networks, a set of constraints become major issues, especially the network stability, the overall throughput and the reliability. This can partial be due to the fact that there is a single root for the mesh tree (RPL DAG root a.k.a. Border router). Introducing additional border router within a single network can avoid critical bottlenecks by balancing the load within the network.
There are several approaches to setup such a multi-border router system and all of them have different levels of complexity and limitations. Here is a non-exhaustive list of the constraints:
- synchronization between the BRs to maintain the RPL tree consistance. Every time there is a change in the DAG, the secondary border router must advertise the change to the master border router because there can only be one DAG root.
- integrity of the security. The BRs must share information about the nodes that are authenticated.
- seamless switching between on BR and another. The nodes should not "know" through which BR they are communicating.
- Reliable backhaul network (Ethernet, LTE, etc.) communication either on LAN or WAN.

As Nanostack is the only current open-source network stack implementing the Wi-SUN standard, the multi-border router implementation has been performed using Mbed OS (Mbed CE should also be compatible).

After investigating Nanostack, the simplest way to forward Wi-SUN packets over the backhaul network is to intercept them between the MAC and PHY layers. This is due to the fact that there is no centralized way to do it at higher level within the stack. Ideally, the packets should be intercepted at between layer 3 (routing) and 2 (MAC) because we need the routing (RPL) information to be included, but MAC-specific information, such as FHSS, timings, etc. is not needed. The problem with doing so is that it implies to emulate a lot of state machines which can be quite complex to achieve. Emulating the PHY layer is much simpler because the data stream is centralized at one place and includes every information required (routing, security, etc.). Based on this analysis, the implementation consists of a Wi-SUN over Ethernet tunnel.

The below diagram shows the architecture of the multi-border router system that is implemented within this repository.

![Multi-BR-1](https://github.com/user-attachments/assets/5269057e-1f8a-4853-ad59-2a2cb079b474)

