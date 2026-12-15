# Lab guide

[Project overview](../README.md) · [Topology diagram](images/topology.jpg)

## Address plan

| WAN design | Link | Site endpoint | Provider endpoint |
| --- | --- | --- | --- |
| Customer edge | HQ | HQ-CE `172.16.1.2/30` (AS 100) | ISP-R `172.16.1.1/30` (AS 64512) |
| Customer edge | Branch | BR-CE `172.16.2.2/30` (AS 200) | ISP-R `172.16.2.1/30` (AS 64512) |
| Site VPN | HQ | HQ-R1 `172.16.1.1/30` (AS 100) | ISB-ISP `172.16.1.2/30` (AS 65000) |
| Site VPN | Branch | BR-R2 `172.16.2.1/30` (AS 200) | ISB-ISP `172.16.2.2/30` (AS 65000) |

In the customer-edge design, VLANs 10 and 20 use `10.1.1.0/24` and `10.1.2.0/24` at HQ, and `10.2.1.0/24` and `10.2.2.0/24` at the branch. The site loopbacks are `10.1.255.254/32` and `10.2.255.254/32`.

In the site VPN design, the protected pair is **HQ `10.1.1.0/24` ↔ branch `10.2.2.0/24`**. The outside peers are `198.51.100.1` and `198.51.100.2`. Both router files specify a `/32` route to the opposite peer through `198.51.100.254`; provide that next hop or adapt the underlay to the lab topology.

## Verification sequence

Run the checks on a compatible device image. The expected observations below are criteria for a lab run, not recorded results.

| Step | Where to check | Expected observation |
| --- | --- | --- |
| 1. Check local attachments | Site routers: `display ip interface brief`; campus switches: `display vlan` | WAN interfaces have the addresses above. Department access ports belong to VLAN 10, and aggregation trunks allow the intended VLANs. |
| 2. Check routing sessions | Provider: `display bgp peer` | Both site peers reach `Established` and report their respective site AS numbers. |
| 3. Check route selection | Site routers: `display bgp routing-table` and `display ip routing-table` | The remote LAN appears in BGP. Inspect its active next hop and outgoing interface in the routing table. |
| 4. Check VPN forwarding | HQ-R1 and BR-R2: inspect the route to the outside peer and the route to the remote LAN | The peer is reachable; protected LAN traffic exits through the interface carrying the IPsec policy. If traffic exits through the ISP-facing interface instead, review routing before testing IKE. |
| 5. Confirm encryption | Generate matching traffic between LAN hosts, then inspect `display ike sa` and `display ipsec sa` on both site routers | Security associations exist, and encrypt/decrypt counters increase in the corresponding directions. A ping between outside peer addresses does not exercise the LAN selectors. |

The VPN files contain the `YourPSK` placeholder and legacy SHA-1 / DH group 2 parameters. Use a private lab key and check the syntax and algorithms supported by the selected image before loading the examples.
