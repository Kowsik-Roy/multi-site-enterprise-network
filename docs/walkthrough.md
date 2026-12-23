# Follow a packet across the WAN

[Project overview](../README.md) · [Network design](design.md) · [Simulation](../simulation/six-site-wan.pkt)

Open the topology in Cisco Packet Tracer. Start in **Realtime** mode and use a copy of the file for the link exercise. The examples below describe the expected behavior of the routing design.

## 1. Request an address in Portugal

Select a Portugal PC and open **Desktop → IP Configuration**. Select **DHCP**. Then open **Desktop → Command Prompt** and run the following commands.

```text
ipconfig /all
ping 12.89.0.1
```

The client belongs to `12.89.0.0/23`. Its gateway is `12.89.0.1`, the mask is `255.255.254.0`, and the DNS server is `12.89.3.12`. The gateway’s helper address forwards the DHCP request to the France router.

To watch the exchange, switch to **Simulation**, filter for DHCP, and request a fresh lease. Use **Capture/Forward** to follow Discover, Offer, Request and Acknowledgment. On the France router, open **CLI** and enter the following commands.

```text
enable
show ip dhcp pool
show ip dhcp binding
```

Compare the PC’s address with the binding for the Portugal pool. Return to **Realtime** before continuing.

## 2. Visit the Argentina LAN

From the Portugal PC, try the following commands.

```text
ping 12.89.3.12
tracert 12.89.3.11
```

The first target is the DNS server. The second is the web server. A first probe can time out while a device learns a local hardware address through ARP. Repeat the probe after the links settle.

| Forwarding point | Where the packet goes next |
| --- | --- |
| Portugal PC | The destination is outside the local /23. Send the packet to 12.89.0.1. |
| R-Portugal | The route to 12.89.3.0/24 selects France at 12.89.6.137. |
| R-France | The route to 12.89.3.0/24 selects Argentina at 12.89.6.129 on the shared /29. |
| R-Argentina | Deliver the packet to 12.89.3.11 on the directly connected LAN. |

Open **Desktop → Web Browser** on the PC and enter `http://12.89.3.11` inside Packet Tracer. For a DNS comparison, open **Services → DNS** on the Argentina DNS server. Find an A record for the web server and use that name in the simulated browser. The name-based request adds a DNS lookup when the address is uncached.

## 3. Compare dynamic and static routing

On R-Germany, open the CLI and enter the following commands.

```text
enable
show ip protocols
show ip route
```

Look for routes marked `R` for RIP and `C` for connected networks. Compare that table with R-Brazil, where `S*` identifies the static default route to Argentina. On R-Portugal, `S` identifies the selected static routes.

## 4. Switch Portugal’s next hop

The direct Portugal–France link uses `12.89.6.136/30`. Two destinations also have a backup route through Spain. In the simulation copy, open R-Portugal’s CLI and record the active routes before taking the link down.

```text
enable
show ip route
configure terminal
interface Serial0/0/0
shutdown
end
show ip route
```

| Destination | Primary next hop | Expected next hop with the link down |
| --- | --- | --- |
| France LAN, 12.89.4.0/24 | 12.89.6.137 | 12.89.6.142 |
| Brazil LAN, 12.89.2.0/24 | 12.89.6.137 | 12.89.6.142 |

The backup entries use administrative distance 5. When the direct path disappears, the router can select those entries through Spain. The Argentina LAN has no matching backup on Portugal. Compare the route for Argentina with the two destinations above.

From the Portugal PC, try `tracert 12.89.4.1` and `tracert 12.89.2.1`. A change in Portugal’s routing table describes only the outbound path. For example, Argentina’s static route back to Portugal still points toward France. Follow the return traffic in **Simulation** mode to see whether replies reach the PC.

Restore the original link on R-Portugal before leaving the exercise.

```text
configure terminal
interface Serial0/0/0
no shutdown
end
show ip interface brief
show ip route
```

Once the link is up, the two primary routes through `12.89.6.137` should take precedence again.
