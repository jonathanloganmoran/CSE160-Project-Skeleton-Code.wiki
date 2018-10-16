# Project #1: Flooding and Neighbor Discovery
We will be implementing _flooding_ and _neighbor discovery_ protocols in this TinyOS simulated network

## Index
1. [[Task 1: Flooding (40%)]]
2. [[Task 2: Neighbor Discovery (50%)]]
3. Design Questions
4. References

## Task 1: Flooding (40%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

**Flooding**
 * _Each node floods a packet to all its neighbors_ <br>
 * _These packets continue to flood until it reaches it's final destination_ <br> 
 * _Must work as pings and ping replies_ <br>
 * _Only use information accessible from the packet and it's headers_ <br>

### Correctness Constraints
 `Packets should not circulate indefinitely`

  * Uses a maximum Time To Live (`TTL`) mechanism to kill packets

 `Sequence numbers should be increased when sending out a new packet`

  * The sequence number (`seq`) is stored in the header of each packet <br> 
  * `seq` is incremented when `sendPackage()` is called 
  * if `myMsg->src == TOS_NODE_ID`

 `No prior knowledge of the topology should exist when using flooding`
  * We assume zero cost metrics (next-hop `cost` == 1) 
  * Avoid deterministic implementations

 `To broadcast to all nodes use the constant broadcasting address`
  * `AM_BROADCAST_ADDR` will flood packets to all neighboring nodes
  * _Warning:_ packet circulation may occur

### New changes
* _New broadcasting protocols in `protocol.h`_ <br>
 `PROTOCOL_PING` <br>
 `PROTOCOL_PINGRPELY`

* _New broadcasting protocols_ <br>
### Pseudocode

### Test cases

## Task 2: Neighbor Discovery (50%)

### Objectives
_Referenced from Dr. Alberto E. Cerpa's Project #1 handout_ <br>

**Neighbor Discovery**
> * _Each node should be able to discover all of it's neighbors_ <br>
> * _Accomplish this without using a new packet type than what is provided_ <br> 
> * _Account for neighbors that drop out of the network_ <br>

<br>

### Correctness constraints
> _Do not use a separate packet type_

> _Use a timer to continuously run neighbor discovery in the background_

### Pseudocode

### Test cases

## Design Questions

## References
