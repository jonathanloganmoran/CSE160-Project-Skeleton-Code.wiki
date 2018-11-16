We will be designing and implementing a protocol for reliable transport, a simplified version of TCP using the provided `tinyOS` framework. <br>

## Index
1. [[Task #1: Connection set-up and tear-down]]
2. [[Task #2: Reliability and Sliding Window]]
3. [[Task #3: Flow control]]
7. [[Design Questions]]
8. [[References]]

## Task #1: Connection set-up and tear-down

### Objectives
Establish a four-tuple connection using a combination of the `src` and `dest` addresses with additional `srcPort` and `destPort` parameters.

### Correctness Constraints
**Connection setup and teardown**
* _Packets containing `SYN`/`ACK`/`FIN` flags **do not** carry payload data_
* _You must support multiple, **concurrent** connections_

### Modifications
#### Connection setup and teardown
Design a transport connection that passes `socket` structures <br>
#### _Completed 11/13, commit: [2682e0e](https://github.com/jonathanloganmoran/CSE160-Project-Skeleton-Code/commit/2682e0ef03f45d6e2a8afa92d3322bbdb1931135)_
* _**NEW** setup_: `SYN`/`SYN+ACK`/`ESTABLISHED` state flags

* _**NEW** setup_: `LISTEN` state and `listen()` client initiation

* _**NEW** timer method_: `TCP` socket

* _**NEW** setup_: `testServer()` and `testClient()` conditions

* _**NEW** teardown_: `closeConnection()` handler

* _**NEW** task method_: write/send buffers using `buff()`

### Pseudocode
#### Connection setup and teardown
#### _Completed 11/13, commit: [2682e0e](https://github.com/jonathanloganmoran/CSE160-Project-Skeleton-Code/commit/2682e0ef03f45d6e2a8afa92d3322bbdb1931135)_
_NEW `TCP` timers_
>
    /* T3.1: init Timer instance for socket routine */

       uses interface Timer<TMilli> as ctimer;
       init socket ctimer routine on `setTestServer()` call
       waits for completed connection state (`40000ms` timeout)

_NEW `testServer()` and `testClient()` conditions_
  * `event void setTestServer(uint8_t port) {`
>
       point to next available socket index
       pull the socket's payload
       set socket src to port

       start socket timer routine (30,000 ms)

  * `event void setTestClient(uint16_t dest, uint8_t srcPort, uint8_t destport, uint16_t bytesize) {`
>
    /* T3.1: establish a client->server connection */

       init socket_store_t pointer
       init TCP_PAYLOAD instance
       get next available socket index
       acquire the next available socket's payload

       assign socket to srcPort
       set socket's dest.port and dest.addr values
       transmit packet with SYN flag
       increment curr_seq

       set socket state to SYN_SENT (awaiting ACK)
       start ctimer TCP routine (`30000ms`)


_NEW `closeConnection()` handler_
>
    /* T3.1: connection teardown (client -> server) */

       init a TCP_PAYLOAD instance
       point to the server `socket_store_t* srcPort` address
    
       set the pending `control.flag` to `FIN`
       init server `src` and `destPort` addresses
       transmit packet with `FIN` request

    /* T3.1: client teardown */

       flag pending socket's state as `CLOSED`
       set the `src` to NULL

<br>
_NEW `buff()` usage_
    * pass `TestSim.py` parameters into `setTestClient( .. )` handler


_NEW socket finder methods_ <br>
  * Returns the next socket with `state == CLOSED`
>
    /* uint8_t getAvailableSocket() { ..
         init TCP header index variable
         init socket instance
         get num of sockets in struct

         look through every socket instance
         get socket payload at i
         check if socket state == CLOSED
           return index if true
       }
  * Returns the socket instance if `src == port`
>
    /* socket_store_t* findSocket(uint8_t port) { ..
         init index variable
         init socket instance
         get num of sockets in struct

         look through every socket instance
         getAddr of socket at i
         check if the socket's src == port ID
           return socket instance if true
       }

### Test Cases
 * TBA

## Task #2: Reliability and Sliding Window

### Objectives
Transmit payload packets reliably using the `seq`/`ACK` fields and timeout/retransmission handling

### Correctness Constraints
#### Reliable Transport
* _The `curr_seq` advances in terms of bytes of sent data_
* _The `ACK` number of a lost packet *should not* increment unless it has been received after retransmission_
* _Encapsulate a separate `curr_seq` number within the `TCP header` fields_
#### Sliding Window
* _Handle complete delivery: use a fixed-size "stop and wait" sliding window scheme_
* _Transmit `16-bit integer` of "data"_
* _A rough estimate of `RTT ~= 40ms` is used (see [[References]])_
* _Device-to-device `RTT = 78 ms` (TinyOS `Active message` benchmark)_

#### Checking Acknowledgements
* **Edge Case #1**: _The `typical` buffer_ 
  Last byte sent is larger than last byte ACKed

* **Edge Case #2**: _The `typical` buffer_
    * `ACK == TRUE` when `prev` has been fully queued

* **Edge Case #3**: _The `wrap around` buffer_
    * `lastSent < lastACK + lastSent`

### Modifications
* _NEW `packet.h` parameters_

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

## Design Questions
  1. _Your transport protocol implementation picks an initial sequence number when establishing a new connection. This might be 1, or it could be a random value. Which is better, and why?_
>
    Starting at random is optimal for non-deterministic requests. Initializing 
    the `current_seq` to start at `1` might cause preemptive errors, since
    the server will expect a `curr_seq` of `1 + 1 = 2` for the next sent packet.
    This becomes a problem when another `client` wishes to transmit concurrently,
    in which a linear incrementing `curr_seq` will overlap the previous connection's
    next expected `curr_seq` value

    Choosing a starting `curr_seq` at random will better ensure that concurrent
    connections will not have overlapping sequence numbers

  2. _Your transport protocol picks the size of a buffer for received data that is used as part of flow control. How large should this buffer be, and why?_
>
    We wish to transmit a "message" (16-bit integer) over the established connection.
    The buffer should contain enough space to hold packets for both setup/teardown
    and data transmission. 
 
    The default buffer allocation is `128 bytes`, or 2^21 bits. The default TCP/IP 
    packet is `48 bytes` in size, but the `socket` packet is only `28`. The default 
    `128 byte` buffer will hold a full `TCP/IP` packet (`client`) and up to three 
    `socket` packet (enough for `SYN/`SYN+ACK`/`FIN` requests). 
 
  3. _Our connection setup protocol is vulnerable to the following attack: The attacker sends a large number of connection request (SYN) packets to a particular node, but never sends any data (This is called a SYN flood). What happens to your implementation if it were attacked in this way? How might you have designed the initial handshake protocol (or the protocol implementation) differently to be more robust to this attack?_
>
    High number of client `SYN` requests will cause server to repeatedly 
    send `ACK` replies, timing out for `30000ms` to establish each connection.

    The attacker (`client`) sending the `SYN` flood will ignore the 
    end-to-end `ACK` requests and continue to flooding the server with `SYN` packets. 

    We attempt to handle this form of attack by requesting a 
    three-way handshake to confirm the end-to-end connection upon 
    noticing dropped messages (or in this case, packets without `data`)

    However, we are still subject to false timeout requests. To fix this,
    we can implement one of several solutions: increasing the size of message queues 
    to reduce the frequency of timeouts, or choosing to leave assigned ports open
    before confirming the connection with a `SYN+ACK` flag (requires a go-back-n
    approach to account for lost packets (if legitimate).

  4. _What happens in your implementation when a sender transfers data but never closes a connection? (This is called a FIN attack.) How might we design the protocol differently to better handle this case?_
>
    A FIN attack can be mitigated by maintaining a backlog of incoming client packets.
    The queue can be handled intermediately, where clients attempting a FIN attack can
    be blacklisted successfully. Another attempt is to drop repeated `FIN` requests
    from the same client.

    Another attempt is to drop repeated `FIN` requests from the same client.
    This can be done in real-time using statistical methods, 
    checking for spoofed sender addresses.
    
## References
### Task #1
  * Sect. 5.3: Tasks and split-phase calls | _[TinyOS Programming Manual, Stanford](http://csl.stanford.edu/~pal/pubs/tos-programming-web.pdf)_
  * Project #3: Tips | _Prof. Alberto Cerpa_
  * Sect. 6.1: Evaluation of TinyOS - Communications | _[TinyOS, UTA](http://crystal.uta.edu/~kumar/cse6306/papers/TinyOS_paper.pdf)_
### Task #2
  * Mote-to-mote communication | _[TinyOS Wiki, Stanford](http://tinyos.stanford.edu/tinyos-wiki/index.php/Mote-mote_radio_communication)_

### Design Questions
  * Sect. 3.2: TCP `SYN` Flooding | _[RFC 4987, IETF 2007](https://tools.ietf.org/html/rfc4987)_