# Routing Terminology

- **Router** — A Layer 3 device that forwards packets between networks using IP addresses.
- **Routing** — The process of selecting paths for data to travel across one or more networks.
- **Packet** — A formatted unit of data sent over a network.
- **IP Address** — A logical address that identifies a device and its network location.
- **Subnet** — A logical division of an IP network.
- **Subnet Mask** — Defines the network and host portions of an IPv4 address.
- **Default Gateway** — The router address used by a host to send traffic outside its local subnet.
- **Route** — A defined path or instruction telling a router how to reach a destination network.
- **Routing Table** — A router's database of known networks and the associated next-hop or exit interface.
- **Destination Network** — The remote network to which traffic is being sent.
- **Next Hop** — The next router or interface through which a packet will be sent.
- **Exit Interface** — The physical or logical interface used to forward a packet.
- **Metric** — A value used to rank routes to the same destination; lower metrics are generally preferred.
- **Administrative Distance (AD)** — A router's preference rating for a routing source; lower AD is preferred.
- **Longest Prefix Match** — The routing rule that selects the most specific matching route for a destination.
- **Connected Route** — A route automatically created for a directly connected network.
- **Static Route** — A manually configured route to a destination network.
- **Dynamic Routing** — A routing protocol that learns and updates routes automatically.
- **Routing Protocol** — A set of rules for routers to exchange network reachability information, such as OSPF or EIGRP.
- **Default Route** — A route used when no more-specific route matches: `0.0.0.0/0` for IPv4 or `::/0` for IPv6.
- **Directly Connected** — A network reachable through an interface configured on the router.
- **Recursive Lookup** — A process of resolving a route's next-hop address through another route.
- **Route Recursion** — Using a next-hop IP address that is itself resolved by a routing-table entry.
- **Equal-Cost Multi-Path (ECMP)** — Multiple routes with the same metric used simultaneously for load balancing.
- **Route Redistribution** — Sharing routing information learned by one routing protocol or source with another.
- **Convergence** — The state when all routers have consistent routing information after a network change.
- **Hop** — One router-to-router journey a packet makes.
- **Hop Count** — The number of routers a packet passes through to reach its destination.
- **Forwarding** — The process of moving a packet out of a router interface toward its destination.
- **Routing** — The Layer 3 decision-making process that determines the best path for packets.
- **Switching** — The Layer 2 process of forwarding frames using MAC addresses within a local network.
- **Routed Port** — A router-like switch interface assigned an IP address and used for routing.
- **SVI (Switched Virtual Interface)** — A virtual Layer 3 interface representing a VLAN on a switch.

## Route Types

- **Local Route** — Identifies the router's own IP address and is usually represented with a `/32` IPv4 prefix.
- **Connected Route** — Represents a network directly attached to an interface.
- **Static Route** — Created manually by a network administrator.
- **Dynamic Route** — Learned through a dynamic routing protocol.
- **Summary Route** — A single route that represents multiple smaller destination networks.
- **Floating Static Route** — A backup static route with a higher administrative distance than the primary route.
- **Null Route** — A route that discards traffic, often used to prevent routing loops or black-hole unwanted traffic.

## Routing Protocol Categories

- **Distance-Vector** — Protocols that determine paths using distance or hop-count information exchanged with neighbors, such as RIP.
- **Link-State** — Protocols that build a complete network topology and calculate routes with an algorithm, such as OSPF or IS-IS.
- **Path-Vector** — Protocols that choose paths using path attributes, such as BGP.
- **IGP (Interior Gateway Protocol)** — A routing protocol used inside an autonomous system, such as OSPF or EIGRP.
- **EGP (Exterior Gateway Protocol)** — A routing protocol used between autonomous systems, commonly BGP.
- **Autonomous System (AS)** — A network or group of networks under one administrative authority using a common routing policy.

## Common Routing Terms

- **FIB (Forwarding Information Base)** — The forwarding table used by hardware or software to quickly forward packets.
- **RIB (Routing Information Base)** — The routing table containing routes learned from all sources.
- **CEF (Cisco Express Forwarding)** — A Cisco forwarding architecture that uses adjacency and forwarding tables for efficient packet switching.
- **TTL (Time to Live)** — A packet field that limits lifespan to prevent packets from looping indefinitely.
- **Black Hole** — A destination or route that silently drops traffic without notifying the sender.
- **Routing Loop** — A forwarding condition in which packets repeatedly cycle between routers.
- **Split Horizon** — A loop-prevention technique that prevents routes from being advertised back on the interface where they were learned.
- **Route Poisoning** — A loop-prevention technique that marks an invalid route as unreachable.
- **Hold-down Timer** — A timer that prevents a router from accepting unreliable route changes after an instability is detected.
