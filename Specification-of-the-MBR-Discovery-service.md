# Multicast DNS (mDNS) MBR discovery service

The mDNS discovery service is composed of two elements:
- An mDNS server running in the MBR.
- An mDNS client running in the BBN.

## Server
The mDNS server must run on the backhaul network interface. It must listen to any UDP request arriving on `FF02::FB` port `5353`. An service must be registered to the mDNS server with the following parameters:

- Service name: `WS-BR:<Wi-SUN network name>` where `<Wi-SUN network name>` corresponds to the name of the Wi-SUN network hold by the MBR.
- Service type: `WsBBLink`
- Service port: `30156`

## Client
The mDNS client must send the following request over UDP on `FF02::FB` port `5353` to discover the MBR matching their Wi-SUN network on the LAN.

Format of the question:
- `"WS-BR:<Wi-SUN network name"[length of service name]"WsBBLink"[length of "WsBBLink"]"local"[length of "local"]"\0"`
- RR TYPE: QTYPE = A request for all records
- RR CLASS: IN = The internet

Once the question has been sent, the client should wait for 3 seconds to receive an answer. If there is no answer, it can either mean that the MBR is not available for this Wi-SUN network name or that the packet has been lost. If a answer has been received, the client must parse the service name of the received packet to verify that everything is alright. It can then notify the WsBBLink service the success or the failure.


## Sequence diagram of an MBR discovery

![MBR-Discovery-service](https://github.com/user-attachments/assets/465a5b01-0431-45c0-b985-72013dff4853)

# WAN compatible discovery service using external server

The implementation of a WAN compatible discovery server is left free to the user. This should use a global routable server reachable by any MBR and BBN. Its IP address could be resolved using DNS. The MBR should advertise their information (Wi-SUN network name) to server which is responsible to store them along with their IP address. When a BBN want to know the IP address of its BBN, it asks the server for it and the server should lookup if it has the MBR entry for the corresponding Wi-SUN network name and reply the MBR information to the BBN. The should not store information about BBNs.