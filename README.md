# My CCNA Progress Portfolio

I’m building my networking skills through hands-on labs as I prepare for the CCNA. This repository records what I build, test, and learn along the way.

## Project 1: Small Office Network Lab

**Environment:** Cisco Modeling Labs  
**Status:** Built and connectivity tested

### Topology

![Small office network topology](office-network-topology.png)

The lab has separate staff, guest, and server networks connected through an office switch and edge router to a simulated ISP and test server.

### What I practiced

- VLANs and 802.1Q trunking
- Inter-VLAN routing with router subinterfaces
- DHCP for staff and guest clients
- Guest access control with an extended ACL
- DHCP snooping, Dynamic ARP Inspection, and port security
- NAT overload and a static default route
- OSPF neighbor formation and route exchange

### Verification

- Staff and guest clients received DHCP leases.
- Guest traffic to the staff and server networks was blocked by the ACL.
- The office and ISP routers formed a FULL OSPF neighbor relationship.
- The App-Server pinged the Internet-Test-Server successfully with no packet loss.

### What I learned

- ACLs process entries from top to bottom and use the first match.
- Routers prefer the most specific matching route before comparing administrative distance.
- OSPF passive interfaces advertise a network without forming neighbors on that interface.
- Dynamic routing can exchange routes even in a lab with only one path; redundancy needs additional paths.

### Progress log

- **December 2026:** Built and tested the small office network; documented the topology and key results.
- **Next:** Continue CCNA labs and add new project notes as I learn.
