# Requirements

- Connectivity
  * _Basic Connectivity_:
    must make sure nodes in the network are connected with each other directly/indirectly.
    The challenge is **scalability**: to support growth to an arbitrarily large size.
  * _Host-to-host connectivity_:
    To achieve this, we need to assign an _address_ to each node that is reachable on the network       (including support broadcast and multicast connectivity).
  * Be able to use this address to route messages toward the appropriate destination node(s).
- Cost-effective Resource Sharing
  * statistical multiplexing
  * packet(fixed size of the block of dat) switch, everyone gets its chance to deliver packet, packets maybe interleaved, get assembled together on the destination.
  * efficiency is a key requirement for computer networks, this leads to packet switching as as the strategy of choice.
- Support for Common Services
  * challenge is to identify the right set of common services used by network applications
  * hide the complexity of the network from applications without overly constraining application designer.
  * views the network as providing logical channels over which application-level processes can communicate with each other. Challenge is to recognize what functionality the channels should provide to applications. like TCP or UDP? Usually a network provides a variety of channels to meet application needs.
- Reliability
  * bit errors over physical links
  * a complete packet is lost by the network
  * failure at node and link level. e.g. physical link is cut, computers down

## Conclusion of requirements
- Requirements change over time, so as network technologies!
- **Connectivity** thinks of computer networks as a collection of computers connected together.
- **Cost-effective Resource Sharing** views computer networks as simply delivering packets among a collections of computers.
- **Support for Common Services** takes view point of network applications.

> block quote