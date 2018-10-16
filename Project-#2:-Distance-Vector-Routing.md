We will be building a network-layer multi-hop routing function using the DVR split-horizon poison reverse protocol in a simulated TinyOS network

## Index
1. [[Task 1: Distance Vector implementation (70%)]]
2. [[Task 2: Split Horizon with Poison Reverse (20%)]]
3. [[Design Questions]]
4. References

## Task 1: Distance Vector implementation (70%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #2 handout_ <br>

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

#### _New `packet.h` parameters_
* changes to enum { .. }
>
     MAX_TTL = 10
     NEIGHBOR_LIFESPAN = 3
     INFINITE_COST = 0
* new `nx_struct neighbor { ..}` type
>
     id      // to identify neighbor node 
     TTL     // to handle neighbor death


#### _New neighbor refresh routine_ <br>
* _New neighbor refresh `ntimer`_ <br>
* _New neighbor update table `nRefresher`_ <br>
  >  Pushes changes to `nList`

#### _New routing routine_ <br>
* _New `route` struct_ <br>
  > `typedef nx_struct route { .. }` in `packet.h`
* _New forwarding + routing tables_ <br>
> 
     forwardTable  // detect local nList changes
     routeTable    // update when forwardTable changes

* _New routing protocol in `protocol.h`_ <br>
>
     bool found    // flags new or changed nodes 
                   // from `forwardTable` and `routeTable`

#### _New global route handling_
* _Detect second `found` flag_
  > used for later Split Horizon Poison Reverse implementation

### Pseudocode


### Test cases
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Handling topological changes
> * _Check to see if pings work in different topologies where links can be broken_ <br>

TBA

## Task 2: Split Horizon with Poison Reverse (20%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Shortest-Path Calculation
> 
    Keep an up-to-date routing table and determine 
    the next-hop required to forward a packet to its destination

#### Forwaring
> 
    Send packet using next-hop
    From the returned `n_id` in the routing table

### Correctness Constraints
_Send DVR updates to immediate neighbors only_ <br>

_Find an optimal timer period to send updates_ <br>

_Use a separate AM channel to send distance vectors_<br>

_Reduce packet circulation by the use of `max_cost`_ <br>

_Assume link quality estimates will be calculated_ <br>

### Modifications

#### _New routing protocols_
* Check for neighbor connections
  > `NEIGHBOR_REQUEST = 10`
* Handle successful neighbor reply
  > `NEIGHBOR_RECEIVE = 11`
* Catch route updates
  > `NEIGHBOR_ROUTEUPDATE = 8`

#### _New routing timer_
* check if updates have been found
  > 
   `rtimer` in `Node.nc`

### Pseudocode


### Test cases
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Handling topological changes
> * _Check to see if pings work in different topologies where links can be broken_ <br>

TBA

## Design Questions

1. What are the pros and cons of using distance vector routing over link-state routing?
> 
    DVR: better for smaller networks, inefficient knowledge convergence
    LS: better scalability, can handle network changes using flooding

2. Does your routing algorithm produce symmetric routes (that follow the same path from X to Y in reverse when going from Y to X)?
 > 
    this implementation produces symmetric routing
    the most-efficient route will likely be symmetric (bc uniform costs and double-linked route config)
    even with varying topology and non-uniform hop-metrics, routes will not likely change for this net
3. What if a node advertised itself as having a route to some nodes, but never forwards the packets to those nodes? Is there anything you can do in your implementation to handle this case? 
 > 
    routes that aren’t chosen still remain in the routing table
    the most-efficient route will always  be chosen
    there is no change in functionality when choosing to store inefficient routes
    in split horizon-poison reverse, this is properly handled

4. What happens if a distance vector packet is lost or corrupted?
 > 
    the route will not be advertised through the network
    forward and route tables do not receive any update
    can be handled using link-state routing
    a route-request will manually  trigger an update

5. What would happen if a node alternated between advertising and withdrawing a route to a node every few milliseconds? How might you modify your implementation to deal with this case?
 > 
    a metric can be chosen to prevent congestion and handle NEIGHBORREPLY delay
    updates are only broadcasted when TTL = 0
    forward and route tables do not receive any updates if NEIGHBOR_LIFESPAN > 0 



