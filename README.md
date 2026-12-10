# CYB200L: Network Protocols and Services Lab

Lab work from **CYB200L** at **ECPI University** (fall 2026). Over five weeks I built a simulated hospital server room network in **Cisco Packet Tracer**, connected it to the Internet, secured it, and troubleshot it.

## Skills practiced

- Racking, cabling and console access for routers and switches
- IP addressing and redundant server connections
- Default, static and dynamic routing to the Internet
- VLANs and DHCP
- Router and switch hardening (access control, encrypted passwords, switch security)
- Structured network troubleshooting

---

## Week 1: Server room

**Labs 1.3 and 1.4**

- **What I did:** Racked the equipment in the server room and Internet rack, renamed devices, and made console connections. Then I added redundancy by installing multiple network cards (NICs) in the servers, cabling them to switches, and assigning IP addresses.
- **What I learned:** In a hospital or any enterprise data center, physical layout, consistent naming and redundant links are what keep critical systems reachable when a single cable or card fails.

## Week 2: Static routing to the Internet

**Labs 2.2 and 2.3**

- **What I did:** Added and connected more equipment in the communication room, including routers, CSU/DSUs and switches. Then I configured default and static routes so the local network could reach the Internet.
- **What I learned:** A router only forwards traffic it has a route for. Default and static routes are simple and predictable, but each one has to be added and maintained by hand.

## Week 3: Dynamic routing and network growth

**Labs 3.2 and 3.3**

- **What I did:** Moved from static routes to a dynamic routing protocol, so routers learn and share routes automatically. Then I added a third router with serial connections and set up VLANs with DHCP.
- **What I learned:** Dynamic routing scales better as a network grows. When more than one routing source knows a path, the router uses administrative distance to decide which one to trust.

## Week 4: Network and switch security

**Labs 4.2 and 4.3**

- **What I did:** Hardened the routers and switches by controlling who can access them and encrypting sensitive configuration information. Then I applied switch-level security settings to block unauthorized devices and keep the network stable.
- **What I learned:** Security starts in the device configuration. A network that works but is left at default settings is still an easy target.

## Week 5: Troubleshooting

**Lab 5.2**

- **What I did:** Worked through a network with problems caused by misconfigurations, hardware issues and missing settings. I isolated each root cause and applied the fix.
- **What I learned:** A structured approach (define the problem, gather information, test one cause at a time, document the fix) is faster and safer than guessing. Fixes made while troubleshooting have to be checked so they don't open security holes.

---

## Tools

Cisco Packet Tracer, VCASTLE virtual labs

## Screenshots

Topology screenshots for each week will be added to the `screenshots/` folder.

> Completed lab files are not posted here, to respect ECPI's academic integrity policy.
