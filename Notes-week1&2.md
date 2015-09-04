# Week-1

## Paul Baran's Paper

- Redundancy level is 2 when each link is shared by two nodes.
- When the network of `n` nodes is a clique, there are `n^2` links, then the redundancy level is `n`.
- Hot-potato routing mentioned in the paper is not the same as the [hot-potato routing](https://en.wikipedia.org/wiki/Hot-potato_and_cold-potato_routing) we have today.
- The paper doesn't talk about how to initialize routing tables.

## Miscellaneous

- The idea of IP network is build "dumb" network, only functionality is forwarding packet. Conceptually very simple, but implementation is not.
- Computer networks emerged in 1960s because of the emergence of digital computers, they need a way to interconnect with each other. Nowadays, the trend of Internet has shift to more speed, mobility and content centric. Different environment, different requirements.

# Week-2
- In 1970s, satellite has bigger bandwidth than land line, but delay is significant.
- IP basically is a inter-connection protocol.
- Ethernet vs. Token-ring. Ethernet card is cheap due to simple protocol. Ethernet protocol is like an intersection without any control, everyone tries to get through, but if collision happens, just back off, then try again. Token-ring is like a 4-way stop sign, better control, but its design is complicated. Eventually, Ethernet stands out as the favorable choice for LAN.
- Philosophy of the Internet design: try to push the state to the end users, make the network simple. But for better QoS, e.g, if we want to make reservation for smooth streaming video, the router has to maintain some states. For example, AT&T provides RSVP service for IBM to build their VPN. But usually, ISP will just increase bandwidth for better service.
- For home router, you can configure priority yourself. For example, give ssh port high priority (for remote login) while giving bit torrent low priority other wise it will consume all the bandwidth.
- Internet debugging: send 100 packets, see how many lost.
- SDN separates control & data, can make link utilization very high.
- When we login to www.chase.com, we only trust end entities, that is, client web browser and chase web server. We don't put any trust in network.

## Paper: "The Design Philosophy of the DARPA Internet Protocols"
- What features you'd like to introduce if you design the Internet architecture. For example, security, privacy, mobility.



