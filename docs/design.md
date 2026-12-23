# Network design

[Project overview](../README.md) · [Walkthrough](walkthrough.md) · [Illustrated guide](network-guide.pdf)

## Topology

Each site connects its LAN to the router’s G0/0 interface. France, Spain and Argentina also use G0/1 to share a transit network. Five serial links connect router pairs. The [interface list](../data/router-interfaces.csv) maps every router port to its segment.

![Logical connections and transit prefixes](diagrams/topology.png)

| Network | Router interfaces and addresses |
| --- | --- |
| 12.89.6.128/29 | Argentina G0/1 (12.89.6.129) · France G0/1 (12.89.6.130) · Spain G0/1 (12.89.6.131) |
| 12.89.6.136/30 | France S0/0/0 (12.89.6.137) · Portugal S0/0/0 (12.89.6.138) |
| 12.89.6.140/30 | Portugal S0/0/1 (12.89.6.141) · Spain S0/0/0 (12.89.6.142) |
| 12.89.6.144/30 | Germany S0/0/0 (12.89.6.146) · Spain S0/0/1 (12.89.6.145) |
| 12.89.6.148/30 | France S0/0/1 (12.89.6.150) · Germany S0/0/1 (12.89.6.149) |
| 12.89.6.152/30 | Argentina S0/0/0 (12.89.6.153) · Brazil S0/0/0 (12.89.6.154) |

## How the address space is divided

The VLSM tree starts with the first /21 of the lab’s /16 block. The /21 contains 2,048 addresses from 12.89.0.0 to 12.89.7.255. The design uses the following branches.

- **12.89.0.0/22** splits into two /23 blocks. Portugal uses the first. Brazil and Argentina split the second into two /24 networks.
- **12.89.4.0/22** contains France and Germany in the first two /24 networks. Spain uses the lower half of 12.89.6.0/24. The upper half provides space for the transit networks. The 12.89.7.0/24 block remains free.
- **12.89.6.128/25** contains the transit subnets. Its first /27 holds a /29 for the shared segment and five /30 serial links. The remaining /30 within that /27 begins at 12.89.6.156.

![Allocation tree with LAN and transit branches](diagrams/vlsm-tree.png)

| Segment | Network | Subnet mask | First host | Last host | Broadcast | Usable hosts |
| --- | --- | --- | --- | --- | --- | --- |
| Portugal | 12.89.0.0/23 | 255.255.254.0 | 12.89.0.1 | 12.89.1.254 | 12.89.1.255 | 510 |
| Brazil | 12.89.2.0/24 | 255.255.255.0 | 12.89.2.1 | 12.89.2.254 | 12.89.2.255 | 254 |
| Argentina | 12.89.3.0/24 | 255.255.255.0 | 12.89.3.1 | 12.89.3.254 | 12.89.3.255 | 254 |
| France | 12.89.4.0/24 | 255.255.255.0 | 12.89.4.1 | 12.89.4.254 | 12.89.4.255 | 254 |
| Germany | 12.89.5.0/24 | 255.255.255.0 | 12.89.5.1 | 12.89.5.254 | 12.89.5.255 | 254 |
| Spain | 12.89.6.0/25 | 255.255.255.128 | 12.89.6.1 | 12.89.6.126 | 12.89.6.127 | 126 |
| Shared transit | 12.89.6.128/29 | 255.255.255.248 | 12.89.6.129 | 12.89.6.134 | 12.89.6.135 | 6 |
| France – Portugal | 12.89.6.136/30 | 255.255.255.252 | 12.89.6.137 | 12.89.6.138 | 12.89.6.139 | 2 |
| Portugal – Spain | 12.89.6.140/30 | 255.255.255.252 | 12.89.6.141 | 12.89.6.142 | 12.89.6.143 | 2 |
| Spain – Germany | 12.89.6.144/30 | 255.255.255.252 | 12.89.6.145 | 12.89.6.146 | 12.89.6.147 | 2 |
| Germany – France | 12.89.6.148/30 | 255.255.255.252 | 12.89.6.149 | 12.89.6.150 | 12.89.6.151 | 2 |
| Argentina – Brazil | 12.89.6.152/30 | 255.255.255.252 | 12.89.6.153 | 12.89.6.154 | 12.89.6.155 | 2 |

The last column counts usable addresses before gateways, servers and other devices are assigned. The first usable address in each LAN is the default gateway. The shared network has six usable addresses, three of which belong to routers.

## Routing decisions

France, Spain and Germany run RIPv2 with automatic summarization disabled. France and Spain redistribute static routes with a metric of 1. That lets Germany learn routes to networks outside the RIP group. The IOS command `network 12.0.0.0` selects interfaces in the 12.x.x.x major network. The addressing plan itself uses the lab’s 12.89.0.0/16 block.

Argentina has static paths toward France and Spain and a separate route to Brazil. Its two entries for Germany have equal administrative distance. Brazil uses a default route through Argentina at `12.89.6.153`.

Portugal has a different arrangement. Its preferred next hop for the French and Brazilian LANs is France. Its floating static routes for those destinations point to Spain. The following pair illustrates the difference in administrative distance.

```text
ip route 12.89.4.0 255.255.255.0 12.89.6.137
ip route 12.89.4.0 255.255.255.0 12.89.6.142 5
```

The first entry uses the default static distance of 1. The second becomes eligible when the preferred route is unavailable. See the [static route table](../data/static-routes.csv) for all 29 entries, including the default route and both backups.

## DHCP and fixed addresses

| Client LAN | DHCP source | Delivery |
| --- | --- | --- |
| France | R-France, 12.89.4.1 | Local pool |
| Spain | R-France, 12.89.4.1 | Relay on 12.89.6.1 |
| Germany | R-France, 12.89.4.1 | Relay on 12.89.5.1 |
| Portugal | R-France, 12.89.4.1 | Relay on 12.89.0.1 |
| Argentina | DHCP-Argentina, 12.89.3.13 | Local server |
| Brazil | DHCP-Brazil, 12.89.2.13 | Local server |

R-France reserves the first 30 usable addresses in each of its four pools. Each relay uses `ip helper-address 12.89.4.1` on its LAN interface. The relay’s address identifies the client subnet so the server can select the correct pool. The four router pools supply `12.89.3.12` as the DNS server.

## Services and endpoints

Each site has two DHCP clients, a mail server and a printer. France and Argentina also provide web servers. Argentina hosts DNS. Argentina and Brazil have dedicated DHCP servers.

| Service | Addressing convention |
| --- | --- |
| Mail | The tenth usable address in each LAN |
| HTTP | 12.89.4.11 in France and 12.89.3.11 in Argentina |
| DNS | 12.89.3.12 in Argentina |
| Local DHCP servers | 12.89.3.13 in Argentina and 12.89.2.13 in Brazil |
| Printers | The twentieth usable address in each LAN |

The [endpoint plan](../data/endpoints.csv) lists addresses and masks for all 29 end devices. The [router commands](../configs/) cover the routed interfaces, static routes, RIPv2 and the four DHCP pools. Server applications use Packet Tracer’s **Services** tab.
