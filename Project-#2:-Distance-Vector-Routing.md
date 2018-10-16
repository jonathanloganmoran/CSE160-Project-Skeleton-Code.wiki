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
* new `nx_struct neighbor { ..}` type

#### _New neighbor refresh routine_ <br>
* _New neighbor refresh `ntimer`_ <br>
* _New neighbor update table `nRefresher`_ <br>

#### _New routing routine_ <br>
* _New `route` struct_ <br>
* _New forwarding + routing tables_ <br>

* _New routing protocol in `protocol.h`_ <br>

#### _New global route handling_
* _Detect second `found` flag_

### Pseudocode

#### _New `packet.h` parameters_
* changes to `enum { .. }`
>
     MAX_TTL = 10
     NEIGHBOR_LIFESPAN = 3    // number of missed neighbor updates before assumed death
     INFINITE_COST = 0        // using split horizon poison reverse

* new `nx_struct neighbor { .. }neighbor;` type
>
     id                      // to identify neighbor node 
     TTL                     // to handle neighbor death

#### _New neighbor refresh routine_ <br>
* New neighbor refresh `ntimer` <br>
>   
    /* ntimer.fired() has the following variables: 
         * bool found        // flag if not in nList
         * bool empty        // flag if nRefresher is empty
         * neighbor n        // element from nList
         * neighbor nr       // element from nRefresher
         * neighbor* np;     // pointer to reduce TTL for each nList neighbor
         * uint16_t i;       // loop iterators
         * uint16_t j;
         * uint16_t nsize;   // size of nList
         * uint16_t nrsize;  // size of nRefresher
         */

     /* ntimer.fired() performs the following neighbor refresh process:
         * EVERY 20MS, DO THE FOLLOWING NEIGHBOR
         * for i = 0 to nsize { reduce TTL for all neighbors in nList }
         * check if nRefresher isEmpty() 
         *
         * HANDLE UPDATES
         * while(!empty) { 
         *    pop each element from nRefresher
         *    set bool found = FALSE
         *    for j = 0 to nsize {
         *        fetch getAddr(j) from nList
         *        check if np->id == nr.id was already in nList
         *        if true: set TTL to NEIGHBOR_LIFESPAN, flag found = TRUE and break loop
         *    if found == FALSE { neighbor wasn't already in nList
         *        put nr into nList
         *
         * CHECK TTL CONDITION
         * for i = 0 to nsize { wipe changes from nList
         *     fetch first element from nList
         *     if TTL > 0 { push n back to nList }
         *
         * BROADCAST NEIGHBOR REFRESH PACKET
         * makePack( see Modifications section for parameters)

    /* INITIALIZE TIMER */

    /* NodeC.nc: init new timer interface */
    components new TimerMilliC() as ntimerC;
    components Node.ntimer -> ntimerC;

    /* Node.nc: wire timer */
    uses interface Timer<TMilli> as ntimer;

    /* Node.nc: initialize periodic timer */
    event void Boot.booted(){
        call ntimer.startPeriodic(2000000);
    
    /* Node.nc: give timer functionality
    event void ntimer.fired() { /* HANDLE NEIGHBOR REFRESH */ }

    /* 


* _New neighbor update table `nRefresher`_ <br>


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


#### _New `packet.h` parameters_
#### _New `nx_struct route` type_
#### _New routing protocols_
* `NEIGHBOR_REQUEST` Check neighbor connections
* `NEIGHBOR_RECEIVE` Handle successful neighbor reply
* `NEIGHBOR_ROUTEUPDATE` Send route updates
#### _New routing timer_
* check if updates have been found


### Pseudocode


#### _New `packet.h` parameters_

##### _NEW `nx_struct route { .. }route;` type_
>
     dest                      // stores node_id of route dest
     next                      // next-hop neighbor_id to reach dest
     cost                      // the real_hop count to dest from shortest_path

##### _NEW routing protocols_
>
     NEIGHBOR_REQUEST = 10     // check for neighbor connections
     NEIGHBOR_RECEIVE = 11     // handle successful neighbor reply
     NEIGHBOR_ROUTEUPDATE = 8  // send route updates

#### _New routing update routine_ <br>
##### _NEW routing table refresh `rtimer`_ <br>
>   
    /* rtimer.fired() has the following variables: 
         * bool found                // flag if dest is in forwardTable
         * bool empty                // unused in rtimer -- checks before
         * neighbor n                // element from nList
         * route r                   // element from forwardTable
         * route* rp                 // pointer to routeTable element
         * uint16_t i;
   	 * uint16_t j;
   	 * uint16_t fsize;           // size of forwardTable
   	 * uint16_t nsize;           // size of nList
   	 * uint16_t rsize;           // size of routeTable
     */
>
     /* rtimer.fired() performs the following routing table update process:
         * EVERY 20MS, DO ROUTINE:
         *
         * for i = 0 to nsize {
         *     get(i) from nList 
         *     flag found = FALSE
         *     for j = 0 to fsize {              CHECK FOR FORWARDING UPDATES
         *         get(j) from forwardTable
         *         if r.dest == n.id { 
         *             flag found = TRUE;        EXISTS IN FORWARDING TABLE
         *             break loop
         *
         * if found == FALSE                     UPDATE NODE DEATH USING POISON REVERSE
         *    set r.dest = n.id
         *    set r.next = n.id
         *    set r.cost = 1
         *    pushback(r) onto forward and route tables
         *    broadcast makePack() with settings for routing
         *    call exclusiveBroadcast(n.id) function
         *    increment currentSeq
         */

##### _NEW neighbor broadcasting method `void exclusiveBroadcast()`_ <br>
>
    /* exclusiveBroadcast(uint16_t exception) broadcasts updates to all neighbors:
         * uint16_t i
         * uint_16t size                               size of nList entries
         * for i = 0 to size {
         *     get(i) from nList 
         *     if n.id != exception {
         *         BROADCAST UPDATES TO ALL BUT SRC NODE
         *         call Sender.send(sendPackage, n.id)

##### _NEW ListC.nc command: `getAddr()`_ <br>
    /* getAddr(uint16_t position) broadcasts updates to all of node's neighbors:
         * uint16_t position is the node_id
     */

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



