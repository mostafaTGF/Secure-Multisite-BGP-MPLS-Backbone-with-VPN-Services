# Multisite Enterprise Backbone

**DEPI graduation project · Huawei Network Administration track**

How does a branch learn the route to headquarters, and which packets should travel inside a VPN? This team project follows both decisions across a three-router WAN, from a departmental VLAN to the provider edge and on to the remote site.

![Lab topology: headquarters, provider network and branch](docs/images/topology.jpg)

## Explore the lab

| Configuration set | Devices | What to trace |
| --- | --- | --- |
| [Customer-edge routing](configs/customer-edge/) | HQ-CE, ISP-R, BR-CE | Follow a VLAN prefix from a tagged subinterface into eBGP and across provider AS 64512. |
| [Site-to-site VPN](configs/site-vpn/) | HQ-R1, ISB-ISP, BR-R2 | Compare the route learned through AS 65000 with the LAN traffic selected by IPsec ACL 3000. |
| [Campus switching](configs/campus/) | Four aggregation switches and one access example | Compare department access VLAN 10 with the aggregation trunks carrying VLANs 10, 20, 30 and 40. |

Each `.cfg` file is named after the device's `sysname`. The two WAN designs reuse the same transit subnets with different endpoint assignments. Pick one design per lab instance.

## Walk through a site-to-site flow

1. On [HQ-R1](configs/site-vpn/HQ-R1.cfg), find the DHCP pool for `10.1.1.0/24` and the BGP statement advertising that LAN.
2. On [ISB-ISP](configs/site-vpn/ISB-ISP.cfg), match the HQ and branch peer statements to AS 100 and AS 200.
3. On [BR-R2](configs/site-vpn/BR-R2.cfg), compare ACL 3000 with the HQ selector. The source and destination LANs switch places for return traffic.
4. Use the [address plan and verification guide](docs/lab-guide.md) to check forwarding and IPsec separately. A working BGP session alone does not demonstrate encryption.

**Implementation scope:** The published configurations cover IPv4 eBGP, VLANs, IS-IS examples, DHCP and site-to-site IPsec. The broader project includes MPLS VPN design; this release does not contain a complete MPLS L3VPN implementation or device test captures.
