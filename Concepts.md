## Link
Physical medium by which computers/nodes connected.
- Point to point (between a pair)
- Multiple access (> 2 nodes share a single link)

## Switched Network
A set of _forwarding nodes_ (routers) that are organized in a systematic way.

### Circuit Switched Network
Mainly employed by the telephone system.

How it works: first establishes a dedicated circuit cross a sequence of links, and then allows the source node to send a stream of bits across this circuits to a destination node.

### Packet Switched Network 
Used for majority of computer networks.

It uses _store-and-forward_ strategy. Each node in a _store-and-forward_ network first receives a complete packet over some link, stores the packet in its internal memory (pay attention to memory limitation), and then forwards the complete packet to the next node.

The major reason for using packet switching rather than circuit switching in a computer network is **efficiency**!