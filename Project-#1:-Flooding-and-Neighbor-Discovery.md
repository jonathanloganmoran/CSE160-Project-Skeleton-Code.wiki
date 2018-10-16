We will be implementing _flooding_ and _neighbor discovery_ protocols in this TinyOS simulated network

## Index
1. [[Task 1: Flooding (40%)]]
2. [[Task 2: Neighbor Discovery (50%)]]
3. Design Questions
4. References

## Task 1: Flooding (40%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### **Flooding**
> * _Each node floods a packet to all its neighbors_ <br>
> * _These packets continue to flood until it reaches it's final destination_ <br> 
> * _Must work as pings and ping replies_ <br>
> * _Only use information accessible from the packet and it's headers_ <br>

### Correctness Constraints
_Packets should not circulate indefinitely_

_Sequence numbers should be increased when sending out a new packet_

_No prior knowledge of the topology should exist when using flooding_

_To broadcast to all nodes use the constant broadcasting address_

### Modifications

 #### _New broadcasting protocols in `protocol.h`_
 * `PROTOCOL_PING = 0` <br>
 * `PROTOCOL_PINGRPELY = 1`<br>
 * `PROTOCOL_NEIGHBORPING = 6` <br>
 * `PROTOCOL_NEIGHBORREPLY = 7` <br>

#### _New ping type_
 * `Sender.send(sendPackage, AM_BROADCAST_ADDR)`
 * repeats to nearest neighbors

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
TBA

## Task 2: Neighbor Discovery (50%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

#### Neighbor Discovery
> * _Each node should be able to discover all of it's neighbors_ <br>
> * _Accomplish this without using a new packet type than what is provided_ <br> 
> * _Account for neighbors that drop out of the network_ <br>

<br>

### Correctness constraints
_Do not use a separate packet type_

_Use a timer to continuously run neighbor discovery in the background_

### Modifications
_New timer function in `Node.nc`_

_New `nList` struct in `Node.nc`_

_New handlers in `Receive.receive()`_

### Pseudocode

#### _New timer function in `Node.nc`_
* Runs for `amount` of time recorded in ms <br>
>    `def runTime(self, amount): self.run(amount*1000)`

* Wire component in `NodeC.nc` <br>
>
    `components new TimerMilliC() as myTimerC()`
    `Node.periodicTimer->myTimerC();`

* Initialize timer functionality <br>
>
    interface Timer<TMilli> as periodicTimer();

    // in event void Boot.booted() { .. }
    call periodicTimer.startPeriodic(200000);`
>
_warning:_ `printNeighbor` call will return incomplete/empty <br>
 for short timer or runtime periods
_handle:_ 

* Execute timer on `event void periodicTimer.fired()` <br>
>
    remove all nodes in list with `call nList.popback`
    rebroadcast packet with the following parameters:
    `src`       ->  `TOS_NODE_ID`
    `dest`      ->  `TOS_NODE_ID`
    `TTL`       ->  `MAX_TTL`
    `protocol`  ->  `NEIGHBOR_REQUEST`
    `seq`       ->  `= 0`
>

#### _New `nList` struct in `Node.nc`_
* Accept `neighbor` datatype in wired `nListC` component
>
    components new ListC(neighbor, 64) as nListC;
    // neighbor object type, 64 = max elements
    Node.nList->nListC;

* Initialize functionality in `Node.nc`
>
    uses interface List<neighbor> as nList;

* Add appropriate modifications to `packet.h` payload
>   
    typedef nx_struct_neighbor{}
     // object containing a `neighbor_id`


#### _New handlers in `Receive.receive()`_

* Add pack casting sanity check
>
    /* cast to void pointer */
    if(len==sizeof(pack))
    /* if incoming msg `len` is valid */

* Handle neighbor discovery protocols
>    
     if(myMsg->protocol == NEIGHBOR_REQUEST) {    // packet marked as neighbor ping
         /* rebroadcast makePack() using the `NEIGHBOR_RECIEVE` protocol
          *  modified parameters:
          *  `src = TOS_NODE_ID`, `dest = myMsg->dest`, 
          *  `TTL = myMsg->TTL-1`, `protocol = NEIGHBOR_RECIEVE`
          *
          * General command (without updates):
          * makePack(&sendPackage, src, dest, TTL, protocol, seq, payload, PACKET_MAX_PAYLOAD_SIZE);
          */
      }




      

### Test cases

## Design Questions

## References
