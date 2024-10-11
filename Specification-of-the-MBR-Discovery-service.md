# Multicast DNS (mDNS) MBR discovery service

The mDNS discovery service is composed of two elements:
- An mDNS server running in the MBR.
- An mDNS client running in the BBN.

## Server
The mDNS server must run on the backhaul network interface. It must listen to any UDP request arriving on `FF02::FB` port `5353`. An service must be registered to the mDNS server with the following parameters:

- Service name: `WS-BR:<Wi-SUN network name>` where <Wi-SUN network name> corresponds to the name of the Wi-SUN network hold by the MBR.
- Service type: `WsBBLink`
- Service port: `30156`
