# CSE 360 Viva Question Set

Covers the Packet Tracer experiments in slide sets 2, 4, 5, 6 and 7. The answers are short model points, not full scripts. In a viva, add the example from the topology you built wherever possible.

## A. Packet Tracer and LAN basics

**A1. What is Packet Tracer and why is it used in this course?**
It is a network simulator for routers, switches, PCs, servers and wireless devices. It gives you the Cisco CLI and GUI configuration plus a simulation mode, so you can build and test networks without buying hardware. The behaviour is simplified, but addressing, switching and routing follow the same CCNA-level ideas.

**A2. What do the red and green link lights mean?**
Green means the link is up. Red means the link is down. A red link can be caused by the wrong cable type, an interface that is shut down or has Port Status off, a missing serial clock, or a switch port that has not finished coming up. It is not automatically an IP problem.

**A3. What is the difference between a hub and a switch?**
A hub is a repeater. It sends every incoming frame out of all other ports, so all ports share one collision domain. A switch learns source MAC addresses and port numbers. Once it knows a destination MAC, it forwards the frame only to that port. Each switch port is its own collision domain, but all ports in the same VLAN are still one broadcast domain.

**A4. What is the role of a wireless access point in the wireless experiment?**
It connects wireless clients to the wired LAN. The clients still need IP addresses, masks and, if needed, a gateway in the same subnet. The radio side is shared, so only one client can transmit at a time, but logically it behaves like the same LAN. We verified it with ping and simulation mode.

**A5. Compare collision domains and broadcast domains for a hub, a switch and a router.**
A hub has one collision domain and one broadcast domain. A switch has one collision domain per port, but all ports in a VLAN share one broadcast domain. A router interface is a separate broadcast domain, and each interface normally belongs to a different IP subnet.

**A6. For the address 192.168.1.37 with mask 255.255.255.0, find the network address, broadcast address and usable host range.**
The mask is /24, so the first three octets are the network part. Network: 192.168.1.0. Broadcast: 192.168.1.255. Usable hosts: 192.168.1.1 to 192.168.1.254, which is 254 addresses.

**A7. Why can two PCs in the same subnet communicate without a router?**
Each PC compares the destination IP with its own IP and mask. If the destination is in the same network, the PC ARPs for the destination MAC and sends the frame directly on the LAN. No router is needed because the destination is reachable at Layer 2.

**A8. What is ARP and what does `arp -a` show?**
ARP maps an IPv4 address to a MAC address on the local link. The sender broadcasts "who has this IP, tell me your MAC" and the owner replies with its MAC. `arp -a` shows the PC's ARP cache, which is the list of IP-to-MAC mappings it has learned.

**A9. What is the difference between ARP and DNS?**
ARP resolves an IPv4 address to a MAC address on the local network. DNS resolves a hostname such as `www.ju.edu` to an IP address by asking a DNS server. ARP is local and automatic; DNS needs the DNS server field to be set correctly.

**A10. Why might the first ping to a host fail and the second ping succeed?**
The first packet has to trigger ARP resolution, and the switch also has to learn the MAC address and finish bringing the port up. The first echo request may time out while this happens. If later pings succeed, the network is normally fine. If every ping fails, it is a real fault.

**A11. What is a MAC address and why does routing use IP addresses instead?**
A MAC address is a 48-bit hardware address used on a local link. It has no network hierarchy, so it cannot tell a router which network a destination belongs to. IP addresses are hierarchical and give a network and host part, which is what routers need to choose a path between networks.

**A12. What happens when two PCs on a hub transmit at the same time?**
Their signals collide on the shared medium. With CSMA/CD, the stations detect the collision, send a jam signal, stop, and wait a random backoff time before retrying. This is why a hub allows only one conversation at a time. A switch avoids this by giving each port its own collision domain.

**A13. Why do switch ports stay orange for a while after a cable is connected?**
The switch runs Spanning Tree Protocol to check for loops before forwarding traffic. A port normally passes through listening and learning states before reaching forwarding, which can take about 30 seconds. That is why the slides say to wait before testing.

**A14. What happens if two PCs are given the same IP address?**
Both claim the same address, so ARP replies become ambiguous and traffic may go to the wrong PC or fail intermittently. The duplicate must be removed; every interface in the same subnet needs a unique host address.

**A15. What happens if two hosts in the same physical LAN have different subnet masks?**
They may disagree about whether the other host is local or remote. One host may ARP directly while the other sends to the gateway, so communication can fail or take the wrong path. All hosts in a broadcast domain should use the same mask.

## B. Device access and Cisco IOS

**B1. How do you configure a switch or router from a PC in Packet Tracer?**
Connect a rollover console cable from the PC serial port to the device console port. Open Terminal on the PC and accept the default settings, usually 9600 baud, 8 data bits, no parity and 1 stop bit. You then get the device CLI prompt, such as `Switch>`.

**B2. Name the main Cisco IOS command modes and their prompts.**
User EXEC mode is `Switch>`. Privileged EXEC mode is `Switch#`. Global configuration mode is `Switch(config)#`. Interface configuration is `Switch(config-if)#`. Line configuration is `Switch(config-line)#`. Subinterface configuration is `Switch(config-subif)#`.

**B3. Which commands move you from user mode to global configuration and then to an interface?**
`enable` moves from `>` to `#`. `configure terminal` moves to global configuration. `interface fastEthernet 0/0` moves to interface configuration. `end` returns to privileged mode, and `exit` goes back one level.

**B4. What is the difference between `enable secret` and `enable password`?**
Both protect privileged mode. `enable secret` stores the password in a hashed or encrypted form, so it does not appear as plain text in the configuration. `enable password` is stored in clear text or with weak protection. Cisco recommends `enable secret`; the lab uses `enable secret ju123`.

**B5. What do `line console 0`, `password cseju` and `login` do?**
`line console 0` selects the physical console port. `password cseju` sets its password. `login` tells the device to ask for that password whenever someone connects through the console. Without `login`, the password is not enforced.

**B6. What does `line vty 0 4` mean?**
It selects the five virtual terminal lines numbered 0, 1, 2, 3 and 4. These are used for remote access such as Telnet or SSH. Setting a password on these lines allows up to five remote sessions at the same time. The lab uses the VTY password `imdad`.

**B7. What is the difference between Telnet and SSH?**
Both give a remote CLI session. Telnet sends everything, including passwords, in clear text. SSH encrypts the session, so someone capturing packets cannot read the credentials. SSH is the secure choice; Telnet ports are 23 and SSH uses port 22.

**B8. What is needed before you can Telnet or SSH into a switch or router?**
The device needs a reachable IP address, a working path to it, configured VTY lines with a password or local user, and the correct transport allowed, such as `transport input ssh` for SSH. SSH also needs a hostname, domain name and RSA keys on a real Cisco device.

**B9. What is the difference between running-config and startup-config, and how do you save?**
The running-config is the active configuration in RAM. The startup-config is stored in NVRAM and loaded at boot. If you do not save, a reboot loses your changes. Use `copy running-config startup-config` or the short form `wr`.

**B10. How do you give a router interface an IP address and bring it up?**
Enter interface configuration, for example `interface fastEthernet 0/0`, then `ip address 192.168.1.2 255.255.255.0` and `no shutdown`. Router interfaces are administratively down by default, so `no shutdown` is required. In the Packet Tracer GUI, this is the Port Status checkbox.

**B11. What does `show ip interface brief` tell you?**
It lists each interface with its IP address, address method, status and protocol. `up/up` means the physical link and data-link protocol are both working. `administratively down` means the interface is still in `shutdown` mode.

## C. Client-server, DNS and HTTP

**C1. What is the client-server model in the basic experiment?**
The client, a PC browser or command-line tool, sends requests. The server provides services such as DNS and HTTP. In the first experiment one server acts as both the DNS server and the web server.

**C2. What is a DNS A record?**
An A record maps a hostname to an IPv4 address. In the lab, `www.ju.edu` maps to `192.168.1.3` and `www.du.edu` maps to `192.168.2.3`. DNS resolves the name; it does not resolve a file path or port number.

**C3. What address, mask, gateway and DNS server do the JU and DU hosts use?**
JU uses 192.168.1.0/24 with router interface 192.168.1.4, DNS server 192.168.1.3 and PCs such as 192.168.1.1 and 192.168.1.2. DU uses 192.168.2.0/24 with router interface 192.168.2.4, DNS server 192.168.2.3 and PCs 192.168.2.1 and 192.168.2.2. Each PC's gateway is its side's router address, and its DNS field is its side's server.

**C4. Why does a PC need both a default gateway and a DNS server address?**
The default gateway is the router interface in the PC's own subnet, used for destinations outside that subnet. The DNS server address tells the PC which server to ask when it has a hostname instead of an IP address. They are separate jobs; filling one does not replace the other.

**C5. Why must the DNS service be turned On, not just have records?**
The records are only data. The DNS service is the process that listens for queries and sends answers. If the service is Off, the record table can look correct but name resolution fails. This was a real fault in one of the lab files.

**C6. Why are no static routes needed in the JU/DU experiment?**
The router has one interface in 192.168.1.0/24 and the other in 192.168.2.0/24. Both networks are directly connected, so the router automatically installs connected routes for them. Each PC reaches the other network through its gateway, and the router already knows both sides.

**C7. Why are both DNS records placed on both servers?**
The lab has no DNS hierarchy, forwarding or zone transfer. Each PC is configured to ask only its local server. Therefore the JU server must know both `www.ju.edu` and `www.du.edu`, and the DU server must know both as well. Otherwise a PC asking for the other university's name gets no answer.

**C8. What HTTP settings and files are needed for the JU/DU experiment?**
HTTP must be On. The JU server hosts `ju.html` and the DU server hosts `du.html` under Services, HTTP. The file name must match the URL exactly, including case. The page content is the HTML from the slides.

**C9. What happens step by step when a browser opens `http://www.ju.edu/ju.html`?**
The PC first sends a DNS query for `www.ju.edu` to its configured DNS server. The server replies with 192.168.1.3. The PC then opens an HTTP connection to that IP and asks for `/ju.html`. The web server returns the file, and the browser renders it.

**C10. Does DNS resolve the whole URL?**
No. DNS resolves only the host part, `www.ju.edu`, to an IP address. The `/ju.html` part is the path requested from the web server after the connection is made. The `http://` part selects the HTTP scheme, normally port 80.

**C11. You can ping the server by IP but `ping www.ju.edu` fails. What is the problem?**
IP connectivity is fine, so this is a name resolution problem. Check the PC's DNS server field, that the DNS service is On, that the A record exists with the exact spelling and correct IP, and that the PC can reach the DNS server. Test by pinging the DNS server IP as well.

**C12. Browsing by IP works but browsing by name fails. What does that prove?**
It proves the web server and HTTP path work, and the problem is DNS. Browsing by IP skips DNS, so compare the PC's DNS setting, the DNS service state and the A record. If browsing by IP also fails, the problem is not DNS.

**C13. The name resolves and ping works, but the browser shows 404. What is wrong?**
404 means the web server was reached but the requested file was not found. Check the URL path and spelling, whether the file was added and saved under HTTP, and whether you asked the right server for that file. It is an HTTP file problem, not a DNS or routing problem.

**C14. The browser cannot load the page by name or by IP. What order do you check?**
Start from the bottom: link lights and switch ports, PC IP address, mask and gateway, then ping the gateway and the server IP. Check that the router interfaces are up, then check HTTP service On and the file name. Only after those work should you worry about DNS for the name.

**C15. What do the switch and router each do in the JU/DU network?**
The switch forwards frames inside one LAN using MAC addresses. The router forwards packets between 192.168.1.0/24 and 192.168.2.0/24 using IP addresses. A packet from a JU PC to a DU server goes PC, JU switch, router Fa0/0, router Fa0/1, DU switch, server.

**C16. What do `ping`, `tracert`, `ipconfig` and `arp -a` each show?**
`ping` tests whether a destination replies to ICMP echo. `tracert` lists the router hops on the path. `ipconfig` shows the PC's own IP, mask, gateway and DNS settings. `arp -a` shows the IP-to-MAC mappings the PC has learned.

**C17. What should `tracert` from a JU PC to the DU server show?**
The first hop is the JU router interface 192.168.1.4. The second hop is the destination 192.168.2.3. There is only one router between the two directly connected LANs, so the path is short.

## D. Static routing, two routers and the hub variant

**D1. Why is a default gateway not enough when there are two routers?**
The PC sends remote traffic to its local gateway, Router0. Router0 knows its directly connected networks, but the far LAN behind Router1 is not directly connected. Without a static route, Router0 has no entry for the far network and drops the packet. Router1 also needs a route back for the reply.

**D2. Give the addresses and networks in the two-router topology from slide 4.**
Left LAN 192.168.1.0/24: PC 192.168.1.1, Router0 Fa0/0 192.168.1.2. Middle network 192.168.3.0/24: Router0 Fa0/1 192.168.3.1, Router1 Fa0/0 192.168.3.2. Right LAN 192.168.2.0/24: Router1 Fa0/1 192.168.2.2, PC 192.168.2.1. The PC gateways are 192.168.1.2 and 192.168.2.2.

**D3. In `show ip route`, what does `C` mean and what does `S` mean?**
`C` is a connected route, learned automatically because that network is configured on a local interface. `S` is a static route, entered manually with `ip route`. For example, `S 192.168.2.0/24 [1/0] via 192.168.3.2` means administrative distance 1 and metric 0, using next hop 192.168.3.2.

**D4. Explain the command `ip route 192.168.2.0 255.255.255.0 192.168.3.2`.**
To reach the destination network 192.168.2.0 with mask 255.255.255.0, send the packet to next-hop address 192.168.3.2. On Router0, that next hop is Router1's interface on the shared 192.168.3.0/24 network.

**D5. Why must the next hop be directly connected in these labs?**
The router has to send the packet out of an interface and resolve the next hop's MAC address with ARP. If the next hop is on a directly connected subnet, the router can do this. If it is not directly connected, the router needs another route to reach that next hop, which is not configured in these basic labs.

**D6. Why is a reverse static route necessary?**
A ping needs the echo request to reach the destination and the echo reply to come back. Router0 needs a route to 192.168.2.0, and Router1 needs a route to 192.168.1.0. If the reverse route is missing, the request may arrive but the reply is dropped, so the ping still fails.

**D7. Why must each PC's default gateway be its local router interface, not the far router?**
The gateway must be reachable on the PC's own subnet so the PC can ARP for it. The far router is on a different network and is not reachable directly at Layer 2. The local router is the first hop; it then forwards to the far router.

**D8. Describe the path of a ping from 192.168.1.1 to 192.168.2.1, and state what changes at each router.**
The PC ARPs for gateway 192.168.1.2 and sends the frame to Router0. Router0 removes the Ethernet header, decrements TTL, looks up 192.168.2.0 in its routing table, finds the static route via 192.168.3.2, ARPs for Router1 and sends a new frame out Fa0/1. Router1 receives it, finds 192.168.2.0 directly connected on Fa0/1, ARPs for the PC and delivers it. The source and destination IP addresses stay the same end to end; TTL and the Layer 2 MAC addresses change at every hop.

**D9. Give the addresses in the hub-between-routers topology.**
Left LAN 192.168.2.0/24: PC 192.168.2.1, Router0 Fa0/0 192.168.2.2. Middle hub network 192.168.4.0/24: Router0 Fa1/0 192.168.4.1, middle PC 192.168.4.4, Router1 Fa0/0 192.168.4.2. Right LAN 192.168.3.0/24: Router1 Fa1/0 192.168.3.2, PC 192.168.3.1.

**D10. Why can a hub sit between the two routers without routing?**
The hub is only a Layer 1 repeater. Router0's interface, the middle PC and Router1's interface all share one collision domain and one broadcast domain, so all three must use addresses in 192.168.4.0/24. The hub does not decide paths; the routers still route between 192.168.4.0/24 and the two end LANs.

**D11. Why does the middle PC in the hub topology need no static routes?**
The middle PC is directly connected to 192.168.4.0/24, so both router legs are on its own subnet. It sends traffic for the left or right LAN to its default gateway, 192.168.4.1, and Router0 has the static route to the right LAN. The PC itself only needs an IP, mask and gateway.

**D12. What happens to the IP plan if the hub is replaced by a switch?**
Nothing changes in the IP plan. The switch still keeps all three devices in the same VLAN and broadcast domain, so they remain in 192.168.4.0/24. The switch only learns MAC addresses and reduces collisions by giving each port its own collision domain.

**D13. How many static routes are needed in the hub topology and what are they?**
One static route on each router. Router0 needs 192.168.3.0/24 via 192.168.4.2. Router1 needs 192.168.2.0/24 via 192.168.4.1. Each router already has two connected networks, so it only lacks the far LAN behind the other router.

**D14. A Router1 interface was given 192.168.1.2, the same address as Router0's left interface. Why does that break the lab?**
Two devices cannot own the same IP address. ARP replies become ambiguous and the routers may send traffic to the wrong MAC address. It also means the interface is in the wrong subnet or duplicates an existing address. Every routed interface needs a unique IP in its own subnet.

**D15. An interface shows Port Status off or `administratively down`. Why does the network fail?**
The interface is shut down, so there is no working link. Frames cannot leave or enter, ARP cannot resolve and the connected route is not usable. Fix it with `no shutdown` in CLI or by checking Port Status On in the GUI.

**D16. What are the advantages and disadvantages of static routing?**
Static routing is simple, predictable and has no routing-protocol overhead. It is easy to verify with `show ip route`. The disadvantages are that every route is manual, it does not adapt automatically to failures, and it becomes error-prone as the network grows. Dynamic routing protocols such as RIP or OSPF solve the adaptation problem but add configuration and overhead.

**D17. What is the difference between a routed protocol and a routing protocol?**
A routed protocol carries user data and uses a network-layer address, for example IP. A routing protocol exchanges reachability information between routers, for example RIP or OSPF. These labs use IP as the routed protocol and static configuration instead of a dynamic routing protocol.

**D18. What happens if a static route is configured with the wrong next hop?**
The route may point to a device that cannot deliver the packet, or the next hop may be unreachable. The router either does not install the route or forwards packets into a dead end. Pings fail beyond that point, and `show ip route` shows the wrong next hop. Correct it and verify with `tracert`.

## E. Three routers, serial links and Expt-9

**E1. List the four networks and main addresses in the three-router-in-series experiment.**
Network 1: 192.168.1.0/24, PC0 192.168.1.2 and Router0 Fa0/0 192.168.1.1. Network 2: 192.168.2.0/24, Router0 Fa0/1 192.168.2.1 and Router1 Fa0/0 192.168.2.2. Network 3: 192.168.3.0/24, Router1 Fa0/1 192.168.3.1 and Router2 Fa0/1 192.168.3.2. Network 4: 192.168.4.0/24, Router2 Fa0/0 192.168.4.1 and PC1 192.168.4.2. PC gateways are 192.168.1.1 and 192.168.4.1.

**E2. Why are six static routes needed in total in this experiment?**
Each router has two directly connected networks out of the four total. It therefore lacks routes to the other two networks. Two routes on each of the three routers gives six static routes.

**E3. What static routes are configured on Router0?**
192.168.3.0/24 via 192.168.2.2 and 192.168.4.0/24 via 192.168.2.2. Both remote networks are reached through Router1.

**E4. What static routes are configured on Router1?**
192.168.1.0/24 via 192.168.2.1 and 192.168.4.0/24 via 192.168.3.2. Router1 is in the middle and points left for the left LAN and right for the right LAN.

**E5. What static routes are configured on Router2?**
192.168.1.0/24 via 192.168.3.1 and 192.168.2.0/24 via 192.168.3.1. Both are reached through Router1.

**E6. Could Router0 and Router2 use a default route instead of two static routes each?**
Yes. Router0 is a stub on the left, so `ip route 0.0.0.0 0.0.0.0 192.168.2.2` would send every unknown destination to Router1. Router2 could similarly use a default route via 192.168.3.1. Router1 sits between two sides, so it still needs explicit routes to both end networks; one default route there would send one side's traffic the wrong way.

**E7. What cable type is used between two router Ethernet interfaces, and what symptom appears with the wrong one?**
Router-to-router Ethernet needs a crossover cable because transmit pins on one end must connect to receive pins on the other. A straight-through cable used between two routers leaves the link red in Packet Tracer. Using Automatic or crossover fixes it. PC-to-switch and switch-to-router links normally use straight-through.

**E8. Does every router need to know the full path to the far PC?**
No. Each router only needs an entry that tells it the correct next hop for each destination network. Router0 sends to Router1, Router1 decides whether to send left or right, and Router2 delivers locally. This next-hop decision is repeated at each hop.

**E9. Describe the six networks and interface layout in Expt-9.**
The networks are 192.168.1.0/24, 192.168.2.0/24, 192.168.3.0/24, 192.168.4.0/24, 192.168.5.0/24 and 192.168.6.0/24. Router0 has Fa0/0 192.168.1.2, Fa1/0 192.168.2.2 and Serial2/0 192.168.5.1. Router1 has Fa0/0 192.168.3.2, Serial3/0 192.168.5.2 and Serial2/0 192.168.6.1. Router2 has Serial2/0 192.168.6.2 and Fa0/0 192.168.4.2.

**E10. What are DCE and DTE on a serial link, and why is the clock rate important?**
One end of a serial link is the DCE and supplies the clock; the other end is the DTE and follows it. On Cisco routers the DCE end normally needs `clock rate` configured, for example `clock rate 64000`. If the clock is missing or mismatched, the physical link may be up but the line protocol stays down, so pinging fails. Check `show controllers serial 2/0` to see which end is DCE.

**E11. How many static routes are used in Expt-9 and what is the pattern?**
Ten in total: three on Router0, three on Router1 and four on Router2. Router0 sends 192.168.3.0, 192.168.4.0 and 192.168.6.0 via 192.168.5.2. Router1 sends 192.168.1.0 and 192.168.2.0 via 192.168.5.1, and 192.168.4.0 via 192.168.6.2. Router2 sends 192.168.1.0, 192.168.2.0, 192.168.3.0 and 192.168.5.0 via 192.168.6.1.

**E12. How does a router choose between multiple matching routes?**
It uses the longest prefix match first, so the most specific route wins. If two routes have the same prefix length, it compares administrative distance, then metric. A connected route has administrative distance 0 and a static route has 1, so a connected route wins when both cover the same network.

**E13. Expt-9 reports 75 percent success, so 25 percent of packets are lost. How would you investigate and improve it?**
First repeat the ping to see whether only the first packet is lost because of ARP, or whether loss is consistent. Check all link lights, interface status, serial clocking and encapsulation, then check routing tables on all three routers in both directions. Look for wrong masks, duplicate IPs, wrong next hops or a missing return route. Use `tracert` and simulation mode to find the first device that drops the packet, fix that cause, then ping again until every packet is successful.

**E14. What does `tracert` show in a multi-router topology?**
It lists each Layer 3 hop on the path to the destination, normally three probes per hop with round-trip times. Across Expt-9 the hops are the local router, the serial interface of the next router, the next router after that and finally the destination PC. A line of `*` means no reply at that hop within the timeout.

## F. VLANs, router-on-a-stick and DHCP

**F1. What is a VLAN and why is it used?**
A VLAN is a logical grouping of switch ports into a separate Layer 2 broadcast domain. It lets one physical switch act like several separate LANs. It improves security, reduces unnecessary broadcast traffic and lets devices be grouped by function rather than physical location. Traffic between VLANs needs a router or Layer 3 switch.

**F2. How many broadcast domains and subnets should each VLAN have?**
Each VLAN is one broadcast domain and normally gets one IP subnet. Broadcasts stay inside the VLAN. If two VLANs need to communicate, a router interface or Layer 3 switch routes between their subnets.

**F3. What is the difference between an access port and a trunk port?**
An access port belongs to one VLAN and is used for end devices such as PCs. It sends and receives normal untagged frames. A trunk port carries traffic for multiple VLANs, usually between switches or between a switch and a router, and identifies each frame with an 802.1Q tag.

**F4. What is an 802.1Q tag and what is the native VLAN?**
802.1Q adds a 4-byte tag to an Ethernet frame, including a 12-bit VLAN ID, so the receiving device knows which VLAN the frame belongs to. The native VLAN is the one VLAN whose frames travel untagged on a trunk; by default it is VLAN 1. Both ends of a trunk should agree on the native VLAN.

**F5. What is router-on-a-stick?**
It is a router with one physical interface connected to a switch trunk. The physical interface is divided into subinterfaces, one per VLAN. Each subinterface has `encapsulation dot1q <vlan-id>` and an IP address that acts as the gateway for that VLAN. The router routes packets between VLANs and sends them back out the same physical interface with different tags.

**F6. What does `encapsulation dot1q 10` do, and must the subinterface number match the VLAN ID?**
It tells that subinterface to handle frames tagged with VLAN 10 and to tag outgoing frames with VLAN 10. The subinterface suffix is only a local name. In the slide's first VLAN lab, `fa0/0.1` uses `dot1q 1`, `fa0/0.2` uses `dot1q 10` and `fa0/0.3` uses `dot1q 20`, so the suffix does not have to match. The DHCP version uses `.10` and `.20` only for clarity.

**F7. Write the main switch commands to create VLAN 10 and 20, assign access ports and make Fa0/1 a trunk.**
`vlan 10` then `name A`, `vlan 20` then `name B`. For each PC port, enter interface configuration, use `switchport mode access`, then `switchport access vlan 10` or `20`. On the router-facing port use `interface fa0/1` and `switchport mode trunk`. Check with `show vlan brief`.

**F8. What is the difference between `show vlan brief` and `show interfaces trunk`?**
`show vlan brief` lists VLAN IDs, names, status and the access ports assigned to each VLAN. `show interfaces trunk` shows which ports are trunks, the native VLAN and the allowed and active VLANs on each trunk.

**F9. What path does a packet take between two PCs in the same VLAN, and between two PCs in different VLANs?**
Same VLAN: the switch forwards the frame directly between the access ports using MAC addresses; no router is involved. Different VLANs: the source frame goes to the switch, is tagged on the trunk, reaches the router subinterface, is routed to the destination VLAN subinterface, goes back tagged over the trunk and is finally sent untagged out the destination access port.

**F10. Why should two VLANs not use the same IP subnet?**
They are separate broadcast domains, and the router needs a distinct connected subnet on each subinterface. Overlapping subnets make routing ambiguous and ARP/broadcast behavior confusing. Each VLAN should have its own network or subnet.

**F11. In the DHCP VLAN lab, what gateway address should a PC in VLAN 10 use?**
The router subinterface for VLAN 10, 192.168.10.1. A PC in VLAN 20 uses 192.168.20.1. These addresses come from the `default-router` command in each DHCP pool and must be in the same subnet as the PC.

**F12. The slide title mentions a Layer 3 switch and router, but what does the configuration actually build?**
The configuration builds router-on-a-stick. The switch is a Layer 2 switch doing access and trunk ports, and the router does the inter-VLAN routing with subinterfaces. A Layer 3 switch alternative would use switched virtual interfaces such as `interface vlan 10` and `ip routing` on the switch itself.

**F13. What is DHCP and what are the four DORA messages?**
DHCP automatically gives a host an IP address, mask, gateway and optionally DNS server. The messages are Discover from the client, Offer from the server, Request from the client and Acknowledgement from the server. The client starts with a broadcast because it does not yet have an IP address.

**F14. Why are addresses 192.168.10.1 to 192.168.10.5 excluded in the DHCP pool?**
The router needs 192.168.10.1 as the VLAN 10 gateway, and the range .2 to .5 is kept for static devices or future use. Excluding them stops the DHCP server from handing out an address that is already assigned, which would cause an IP conflict. The pool therefore starts at .6.

**F15. Write the commands for the VLAN 10 DHCP pool. Why is no `ip helper-address` needed here?**
`ip dhcp pool LAN10`, then `network 192.168.10.0 255.255.255.0`, then `default-router 192.168.10.1`. The router itself is the DHCP server and has a subinterface in each VLAN, so it receives the DHCP broadcast directly on that subinterface. A helper address is only needed when the DHCP server is on a different subnet.

**F16. How does a PC get its address in the DHCP version, and how do you verify it?**
Set the PC's IP configuration to DHCP and wait for the lease. Then open the command prompt and run `ipconfig`. It should show an address from the pool, such as 192.168.10.6 or higher, with mask 255.255.255.0, the correct default gateway and, if configured, the DNS server.

**F17. A VLAN 20 PC does not get a DHCP address. What do you check?**
Check the PC port is an access port in VLAN 20, the uplink is a trunk and allows VLAN 20, and the router has `interface fa0/0.20` with `encapsulation dot1q 20`, an IP in 192.168.20.0/24 and `no shutdown`. Then check the `LAN20` pool network and default-router, the excluded range and that the router's DHCP service is running. Wait for the link to come up before testing.

**F18. Why is a trunk needed between the switch and router in the VLAN lab?**
The link must carry frames for VLAN 10 and VLAN 20 at the same time. An access port can belong to only one VLAN, so it would not pass the other VLAN's traffic. A trunk carries both VLANs with 802.1Q tags, allowing the router's subinterfaces to separate them.

## G. Verification and troubleshooting scenarios

**G1. What do `!`, `.` and `U` mean in a Cisco ping output?**
`!` is a successful echo reply. `.` is a timeout, meaning no reply arrived before the timer expired. `U` means the router received an ICMP unreachable message, often because it has no route to the destination. A router ping sends five echoes by default; a PC ping in Packet Tracer usually sends four.

**G2. A PC can ping its default gateway but cannot ping a host on another network. What do you check next?**
The local link and PC addressing are working because the gateway replies. Check the gateway router's routing table for the remote network, the next-hop address and the far router's interface, then check the return route on the far side. Test hop by hop with `ping` and use `tracert` to see where replies stop.

**G3. All link lights are green, but ping between two networks fails. What is the likely problem?**
Since Layer 1 is up, look at Layer 3 and above: wrong IP or mask, wrong default gateway, missing or wrong static route, a missing return route, duplicate IP addresses, or a VLAN/trunk mismatch. Use `ipconfig`, `show ip interface brief`, `show ip route` and ping the gateway step by step.

**G4. `show ip route` does not show the expected `S` route. What could be wrong?**
The static route was not entered, has the wrong network or mask, points to an unreachable next hop, or the outgoing interface is down. Check the exact `ip route` command, bring up the interface and confirm the next hop is on a connected network. Then verify the route appears in `show ip route`.

**G5. After pinging another host, what does `arp -a` show for a local destination versus a remote destination?**
For a host in the same subnet, it shows that host's IP-to-MAC entry. For a host in another subnet, it shows only the default gateway's MAC address, because the PC addresses the frame to the gateway and never learns the remote host's MAC directly.

**G6. How is simulation mode used to verify a packet path?**
Place a simple PDU from the source to the destination and press Play or Auto Capture. The event list shows each device the packet visits and whether the event is Successful or Dropped. Clicking the packet lets you inspect the OSI layers and see the IP and MAC addresses at each hop, so you can find the exact device where delivery fails.

**G7. `tracert` shows stars at one hop and never reaches the destination. What does that mean?**
Replies are not coming back from that point, so the packet may be dropped there or the return path may be missing. Check whether the previous hop is reachable, whether that router has the next route, whether the link to the next hop is up, and whether the destination has a route back. Compare with `ping` hop by hop and `show ip route`.

**G8. The first ping fails but later pings succeed. Is the network broken?**
Not necessarily. The first packet usually triggers ARP resolution and switch MAC learning, so one early timeout is common, especially just after links come up. If repeated pings still lose packets, then investigate cables, interface status, routing or VLAN configuration.

**G9. Give a four-level checklist for a failed ping in these labs.**
One: physical and data link, checking cable type, red or green lights, `no shutdown`, switch port state and VLAN membership. Two: IP addressing, checking IP, mask, gateway and duplicate addresses. Three: routing, checking connected routes, static routes, next hops and the return route. Four: services, checking DNS, HTTP or DHCP settings if the failure is name resolution, web access or address assignment.

**G10. What is TTL and what happens if static routes form a loop?**
TTL is a hop counter in the IP header. Each router decreases it by one and drops the packet when it reaches zero. If misconfigured static routes point to each other in a loop, packets circulate until TTL expires, so pings fail and `tracert` may show the same routers repeating. Fix the routing entries to break the loop.
