The PHY interceptor must catch any packet transmitted by the MAC layer towards the PHY layer. It must also be able to inject data into the MAC layer.

# Transmission of Wi-SUN packet

When transmitting a packet, the PHY interceptor must intercept the packet coming out of the MAC and extract the destination MAC address, and the "acknowledge required" bit from the header. There are three different scenarios from this point:

The packet is sent from a BBN:
- The destination MAC corresponds to the MBR MAC address: Forward the packet to the WsBBLink service and transmit the packet over the backhaul network
- The destination MAC does not match the MBR MAC address: The packet should be sent over Wi-SUN only **(@todo check this, it might not be true if the packet destination is located on the internet! But it could also work if there is some sort of NAT or encapsulation)**
- The destination MAC address is absent: The packet is a broadcast packet and must be transmitted over both interfaces (WsBBLink and Wi-SUN).

The packet is sent from an MBR:
- The destination MAC corresponds to a registered BBN MAC address: Forward the packet to the WsBBLink service and transmit the packet over the backhaul network to the corresponding BBN.
- The destination MAC does not match any registered BBN MAC address: The packet should be sent over Wi-SUN only.
- The destination MAC address is absent: The packet is a broadcast packet and must be transmitted over both interfaces (WsBBLink and Wi-SUN).

If there is no destination address (broadcast), the PHY interceptor should also avoid sending uselessly duplicate packets (e.g. because of FHSS broadcasting the same packet on each PHY channel). This can be done by extracting the packet type. If a PAS, PA, PCS or PC message is transmitted right after another, the message is identical and should be discarded. This cannot be done directly by comparing the payload of the messages because there are some variable timing information embedded inside the Wi-SUN frames.

If the packet requires an acknowledge is required for the frame, the PHY interceptor must fake an acknowledge and send it to the MAC because the backhaul link treatment might not be fast enough to respond in time.

# Reception of Wi-SUN packet

The reception of any packet in the real PHY layer must be normally forwarded to the MAC layer. Any packet arriving over the backhaul network must be injected into the MAC layer without any treatment.