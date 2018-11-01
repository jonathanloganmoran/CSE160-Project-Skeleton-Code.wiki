We will be designing and implementing a protocol for reliable transport, a simplified version of TCP using the provided `tinyOS` framework. <br>

## Index
1. [[Task #1: Connection set-up and tear-down]]
2. [[Task #2: Reliability and Sliding Window]]
3. [[Task #3: Flow control]]
7. [[Design Questions]]
8. [[References]]

## Task #1: Connection set-up and tear-down

### Objectives
Our goal is to implement a four-tuple connection using a combination of the `src` and `dest` addresses with additional `srcPort` and `destPort` parameters.

### Correctness Constraints
**Connection setup and teardown**
* _Packets containing SYN/ACK/FIN flags do not carry payload data_
* _You must support multiple, concurrent connections_
* _Design a transport connection structure_

### Modifications
* _NEW `TCP` timers_

* _NEW `testServer()` and `testClient()` conditions_

* _NEW `closeConnection()` handler_

* _NEW `buff()` usage_

### Pseudocode
_NEW `TCP` timers_
  * `inboundTCP.startPeriodic(30000);`
  * `outboundTCP.startPeriodic(30000);`

_NEW `testServer()` and `testClient()` conditions_
  * `event void setTestServer(uint8_t port) {`
    * `self == server`
    *  wire inbound timer

  * `event void setTestClient(uint16_t dest, uint8_t srcPort, uint8_t destport, uint16_t bytesize) {`
    * `self == client`
    * wire outbound timer

  * _NEW `closeConnection()` handler_
    * `self == client`
    * handle `ACK` and `FIN` requests

  * _NEW `buff()` usage_
    * pass `TestSim.py` parameters into `setTestClient( .. )` handler
    * 
### Test Cases
 * TBA

## Task #2: Reliability and Sliding Window

### Objectives
Our goal is to transmit payload packets reliably using the `seq` and `ACK` fields to handle timeouts and retransmission.

### Correctness Constraints
**Reliable Transport**
* _The `curr_seq` advances in terms of bytes of sent data_
* _The `ACK` number of a lost packet *should not* increment unless it has been received after retransmission_
* _Design a transport connection structure_

### Modifications
* _NEW `packet.h` parameters_

* _NEW `sockPack` struct_

* _NEW `socket` struct_

* _NEW `join()` conditions_

### Pseudocode
* _NEW `packet.h` parameters_
* init packet and transport parameters
>   
    /* uint8_t SYN */
    /* uint8_t ACK */
    /* uint16_t curr_seq */

_NEW `sockPack` struct_
* `typedef n_struct sockPack { `
    * `nx_uint16_t status`: transmit syn/ack/fin flags
    * `nx_uint16_t TTL`: detect packet loss with a transport layer sequence num

_NEW `socket` struct_
* `typedef n_struct socket { `
    * `nx_uint16_t src`: `node.id` of current node
    * `nx_uint16_t dest`: destination's `node.id`
    * `nx_uint16_t destPort`: *NEW for T3.2*
    * `nx_uint16_t srcPort`: *NEW for T3.2*
    *
    * `sockPack inbound[MAX_TRANS_SIZE]` buffer to store inbound data
    * `sockPack outbound[MAX_TRANS_SIZE]` buffer to store outbound data

### Test Cases
  * TBA

