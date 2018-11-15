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
* _Packets containing `SYN`/`ACK`/`FIN` flags **do not** carry payload data_
* _You must support multiple, concurrent connections_
* _Design a transport connection that passes `socket` structures_

### Modifications
**Connection setup and teardown**
* _NEW (setup): `SYN`/`SYN+ACK`/`ESTABLISHED` state flags_

* _NEW (setup): `LISTEN` state and `listen()` client initiation_

* _NEW (timer method): `TCP` socket_

* _NEW (setup): `testServer()` and `testClient()` conditions_

* _NEW (teardown): `closeConnection()` handler_

* _NEW (task method): write/send buffers using `buff()`_

* _NEW ()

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

**Checking Acknowledgements**
* **Edge Case #1**: _The `typical` buffer_ | 
    * Last byte sent is larger than last byte ACKed

* **Edge Case #2**: _The `typical` buffer_ | 
    * `ACK == TRUE` when `prev` has been fully queued

* **Edge Case #3**: _The `wrap around` buffer_ | 
    * `lastSent < lastACK + lastSent`

### Modifications
* _NEW `packet.h` parameters_

* _NEW `sockPack` struct_

* _NEW `socket` struct_

* _NEW `join()` conditions_

### Pseudocode
* _NEW `packet.h` parameters_
* init packet and transport parameters
>   
    uint8_t SYN                                       // connection request sent
    uint8_t ACK                                       // receive confirmation from server
    /* ESTABLISHED confirms connection setup */
    uint16_t curr_seq               

_NEW `sockPack` struct_
>
     typedef n_struct sockPack { `
         nx_uint16_t status                           // transmit syn/ack/fin flags
         /* detect packet loss with a transport layer sequence num */
         nx_uint16_t TTL                            

_NEW `socket` struct_
>
    typedef n_struct socket { 
        nx_uint16_t src:                              // the current `node.id`
        nx_uint16_t dest:                             // destination `node.id`
        nx_uint16_t destPort:                         // NEW for T3.1
        nx_uint16_t srcPort:                          // NEW for T3.1
        /* init write/send for T3.1 buffers */
        sockPack inbound[MAX_TRANS_SIZE]              // buffer to store inbound data
        sockPack outbound[MAX_TRANS_SIZE]             // buffer to store outbound data

### Test Cases
  * TBA

### References
#### Task #1: Connection set-up and tear-down
  * Sect. 5.3: Tasks and split-phase calls | _[TinyOS Programming Manual, Stanford](http://csl.stanford.edu/~pal/pubs/tos-programming-web.pdf)_
  * Project #3: Tips | _Prof. Alberto Cerpa_
