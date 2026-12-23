# Six-site enterprise WAN in Cisco Packet Tracer

How does a PC in Portugal get an IP address from France and reach a web server in Argentina? This CSE421 project models that journey across six LANs. It combines RIPv2, static routing and DHCP relay in one simulated wide area network.

[Open the simulation file](simulation/six-site-wan.pkt) · [Read the illustrated guide](docs/network-guide.pdf) · [Follow the lab](docs/walkthrough.md)

![Six LANs connected by five serial links and a shared Ethernet segment between France, Spain and Argentina](docs/diagrams/topology.png)

## Run the simulation

1. Download and extract the repository. In Cisco Packet Tracer, choose **File → Open** and select `simulation/six-site-wan.pkt`.
2. Start in **Realtime** mode and let the links come up. The router command files are reference material. You can open the saved topology directly.
3. Select a Portugal PC. In **Desktop → IP Configuration**, select **DHCP**. Open **Command Prompt** and run `ipconfig /all`.
4. Try `ping 12.89.0.1` for the local gateway and `tracert 12.89.3.11` for the web server in Argentina. Use **Simulation** mode to follow the packets hop by hop.

The lab uses the course address block `12.89.0.0/16` inside Packet Tracer. Keep these addresses within the simulation.

## How the sites connect

| Site and router commands | Local subnet | What the router does |
| --- | --- | --- |
| [Portugal](configs/R-Portugal.txt) | 12.89.0.0/23 | Uses static routes and a second path through Spain for two destinations. |
| [Brazil](configs/R-Brazil.txt) | 12.89.2.0/24 | Sends all traffic outside its connected networks to Argentina. |
| [Argentina](configs/R-Argentina.txt) | 12.89.3.0/24 | Connects Brazil to the shared segment and hosts the lab’s DNS server on its LAN. |
| [France](configs/R-France.txt) | 12.89.4.0/24 | Runs four DHCP pools and advertises static routes through RIPv2. |
| [Germany](configs/R-Germany.txt) | 12.89.5.0/24 | Learns routes through RIPv2 and relays DHCP requests to France. |
| [Spain](configs/R-Spain.txt) | 12.89.6.0/25 | Redistributes static routes into RIPv2 and provides Portugal’s alternate path. |

## Address allocation

Variable-length subnet masking (VLSM) gives Portugal a /23 and Spain a /25. Each of the other four LANs uses a /24. A /29 connects three routers on the same segment, and five /30 networks provide two usable addresses each for the serial links.

![VLSM tree showing the six LAN allocations and the transit pool divided into one shared and five point-to-point networks](docs/diagrams/vlsm-tree.png)

## Explore the project

| Resource | Contents |
| --- | --- |
| [Network design](docs/design.md) | Allocations, link endpoints, routing choices, DHCP and application services |
| [Packet walkthrough](docs/walkthrough.md) | A client lease, a web request and a change of route when a serial link goes down |
| [Network guide](docs/network-guide.pdf) | Four printable pages with the topology, VLSM tree, host ranges and lab exercise |
| [Subnet plan](data/subnets.csv) | Network addresses, masks, usable ranges and broadcasts for all 12 subnets |
| [Router interfaces](data/router-interfaces.csv) | Interface names and addresses for the 19 routed interfaces |
| [Endpoints](data/endpoints.csv) | Addressing for 12 PCs, 6 printers and 11 servers |
| [Static routes](data/static-routes.csv) | Destinations, next hops, neighboring routers and administrative distances |
