We will be building a network-layer multi-hop routing function using the DVR split-horizon poison reverse protocol in a simulated TinyOS network

## Index
1. [[Task 1: Distance Vector implementation (70%)]]
2. [[Task 2: Split Horizon with Poison Reverse (20%)]]
3. Design Questions
4. References

## Task 1: Distance Vector implementation (70%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Distance Vector Routing (DVR)
> * _Create a struct in order to store DVR information_ <br> 
> * _Must fit within the size of a normal packet payload_ <br>

#### Routing Information Protocol (RIP)
> * _Implement a simpler form of RIP_ <br>
> * _A small-scale (< 16 hop) network design_ <br>

### Correctness Constraints
_DVR struct must fit within the size of a normal packet payload_ <br>

_Do not use flooding to broadcast route updates_<br>

_Send updates to neighbors directly_ <br>

_Assume no nodes have an `id` larger than `255`_ <br>

_Assume `cost` is hop-based and does not include link quality estimates_ <br>

### Modifications

_New neighbor refresh routine_ <br>

_New neighbor refresh `ntimer`_ <br>


_New `route` struct_ <br>
* `typedef nx_struct route { .. }` in `packet.h`

_New routing protocol in `protocol.h`_ <br>


_New forwarding + routing tables_ <br>
* `forwardTable` 
* `routeTable`


### Pseudocode

 * Uses a maximum Time To Live (`TTL`) mechanism to kill packets

  * The sequence number (`seq`) is stored in the header of each packet <br> 
   
  * `seq` is incremented when `sendPackage()` is called 

  * if `myMsg->src == TOS_NODE_ID`
  * We assume zero cost metrics (next-hop `cost` == 1) 

  * Avoid deterministic implementations
  * `AM_BROADCAST_ADDR` will flood packets to all neighboring nodes
  * _Warning:_ packet circulation may occur


### Test cases
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Handling topological changes
> * _Check to see if pings work in different topologies where links can be broken_ <br>

TBA