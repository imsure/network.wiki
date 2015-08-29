## Network
We can define a network recursively as _consisting of two or more nodes connected by a physical link_, or _as two or more networks connected by a node_.

## Link
Physical medium by which computers/nodes connected.
- Point to point (between a pair)
- Multiple access (> 2 nodes share a single link, but also limited by size)

## Switched Network
A set of _forwarding nodes_ (switches) that are organized in a systematic way.

### Circuit Switched Network
Mainly employed by the telephone system.

How it works: first establishes a dedicated circuit cross a sequence of links, and then allows the source node to send a stream of bits across this circuits to a destination node.

### Packet Switched Network 
Used for majority of computer networks.

It uses _store-and-forward_ strategy. Each node in a _store-and-forward_ network first receives a complete packet over some link, stores the packet in its internal memory (pay attention to memory limitation), and then forwards the complete packet to the next node.

The major reason for using packet switching rather than circuit switching in a computer network is **efficiency**!

## Cloud
Any type of network. (P2P, multiple-access link or switched network).
It distinguishes the nodes inside a cloud and nodes outside of a cloud.
Nodes(switches) inside a cloud play the role of implementing the network, their sole function is to store and forward packets. Nodes outside a cloud play the role of using the network, so they are commonly called hosts, and they support users and run applications.

## Router/Gateway
A node that is connected to two or more networks/clouds, it plays much the same role as a switch.

## Multiplexing
A system resource is shared among multiple users.

## Statistical Multiplexing
- Physical link is shared over time, like STDM;
- Unlike STDM, data is transmitted from each flow on demand rather than during a predetermined time slot.
- Defines an upper bound on the size of the block of data (_**packet**_) that each flow is permitted to transmit at a given time.
