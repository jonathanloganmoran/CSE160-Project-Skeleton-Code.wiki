We will be designing and implementing a protocol for reliable transport, a simplified version of TCP using the provided `tinyOS` framework. <br>

## Index
1. [[Task #1: Connecting to a server]]
2. [[Task #2: Broadcasting a message]]
3. [[Task #3: Unicasting a message]]
7. [[Design Questions]]
8. [[References]]

## Task #1: Connecting to a Server

### Objectives
Establish a connection to the server through `port = 41` at `node id = 1` when a `hello` command has been issued.

### Correctness Constraints
**Connecting to a Server**
* _Packets containing `\r` and `\n` characters signal a terminating message_
* _Once a connection has been established, a `TCPData` pack should be sent_
   * Exclude the port in the message, let server discover the client name

### Modifications
#### Connecting to a Server
Establish a `TCP` connection after initial handshake <br>
* _**NEW** timer method_: `TCPtimer.getNow()`

* _**NEW** teardown_: `closeConnection()` handler

* _**NEW** task method_: write/send buffers using `buff()`

### Pseudocode
#### Connecting to a Server
#### _Completed 12/2, commit: [ca8e5a9](https://github.com/wcrumpton/CSE160-Project-Skeleton-Code/commit/ca8e5a9437633a9449b13a86abeb210183ea417e)_
_NEW timer method_: `TCPtimer.getNow()`
>
    /* T4.1: init new Timer instance for socket routine */

       uses interface Timer<TMilli> as TCPtimer;
       init socket TCPtimer routine on `PROTOCOL_TCP` control flag
       waits for ESTABLISHED->FIN connection states (`now + 2*RTT` timeout)

_NEW `closeConnection()` handler_
>
    /* T4.1: connection teardown (client -> server) */

       init a TCP_PAYLOAD reply instance
       point to the server `socket_store_t* srcPort` address
       set `bytes` to be read

       increment bytes received count until done
       reply with ACK packet and init timeout with TCPtimer.getNow()
       init resentCount = 0

### Test Cases
 * TBA

## Task #2: Broadcasting a Message

### Objectives
Send a message from the server to all connected clients.

### Correctness Constraints
#### Broadcasting a Message
* _The message command should be written on the socket client side_
* _The initial client username must be transmitted in the message_

### Modifications
* _**NEW** socket protocol:_ `PROTOCOL_TCP`

* _**NEW** socket variable:_ `resentCount`

* _**NEW** byte count: `remainder`_

* _**NEW** timer period: `timeout`_

### Pseudocode         
_**NEW** socket protocol: `PROTOCOL_TCP`_
>
    check if dest == TOS_NODE_ID
      init TCP_PAYLOAD reply instance
      init TCP_PAYLOAD* control and socket_store_t* pointers

      cast the control payload and find the destPort socket
      check if SYN control flag
        if socket state == CLOSED
        set state to SYN_RCVD and init TCPtimer
        reply with ACK and forward to server
     
      check if ACK control flag
        if socket state ==  ESTABLISHED
        init remainder for bytes left
        if remainder <= MAX_DATA_PAYLOAD_SIZE
          init data.size to size of remainder
          fill buffer with data.array
          broadcast to server and increment seq
          increment totalSent bytes
          set socket state to FINISHED
        else remainder less than payload size
          fill data.array buffer with remainder
          broadcast packet and increment seq
          init timeout with TCPtimer
          set resentCount = 0 and totalSent to MAX_DATA_PAYLOAD_SIZE
                   
### Test Cases
  * TBA

## Design Questions
  1. _The chat client and server application as described above uses a single transport connection in each direction per client. A different design would use a transport connection per command and reply. Describe the pros and cons of these two designs._
>
    The unidirectional transport connection in Project #4 specifications requires extra overhead, 
    maintaining an active listening state to wait for signal to communicate. The other approach, 
    using a stop-and-wait protocol for the host-to-mote connection through a command and reply 
    handler.

    The downside to a unidirectional transport layer structure is the amount of overhead 
    required to maintain active connections on the server-side. The connection setup flags 
    from the host-to-client may not arrive, resulting in an indefinite stop-and-wait. The 
    upside to unidirectional transport is the ability to forward packets to a destination 
    node without filtering. A packet, if received over a serial port, is assumed to be 
    en-route to a connected destination. This allows us to forgo mote-to-mote routing and 
    only forward to nodes established on the server-side. The other approach is to only 
    verify connections on the server side whenever a certain “appreciable time” (RFC1662) has 
    passed.


  2. _Describe which features of your transport protocol are a good fit to the chat client an server application, and which are not. Are the features that are not a good fit simply unnecessary, or are they problematic, and why? If problematic, how can we best deal with them?_
>
    A problematic aspect of the existing transport protocol is the timer implementation. 
    Our current codebase for Project 3 makes use of a fixed-period timer to perform the 
    routing updates. Our codebase also uses a task-based approach to handle TCP connection 
    states. For the chat client/server application, we repurpose the timer to be a 
    variable-length LCP restart timer to handle time outs and Configure/Terminate-Request 
    packets. 

    The retransmission count, a TCP TTL parameter, can be repurposed to provide assurance 
    that a link can be successfully closed. Because of the asynchronous nature of our 
    stop-and-wait IP datagram transmission, we must consider dropped (erroneous) packets 
    using a retransmission timeout. We must also extend the functionality of a LISTEN state 
    to handle passive-open server-side ability. This allows a client to transmit a request 
    to send after a link close command has been issued.
 
  3. _Read through the HTTP protocol specification covered in class. Describe which features of your transport protocol are a good fit to the web server application, and which are not. 
Are the features that are not a good fit simply unnecessary, or are they problematic, and why? If problematic, how can we best deal with them?_
>
    Flow control from Project #3 is unnecessary in the point-to-point abstraction layer 
    that we are building for Project #4. Handling flow control is done in the data-layer 
    abstraction, and avoided in the point-to-point for simplicity (RFC 1547). The reason 
    for this is the required overhead, where the point-to-point cannot reliably transmit 
    sliding window packets. Link quality can be handled in a similar fashion as Project #3,
    providing a full-duplex quality monitoring implementation that allows the server-side 
    to remain in a partial-open or full-open state. This requires the use of two variants of 
    our FIN packet, extending its representation to handle Terminate-Request and Terminate-Ack 
    flags. 
    
    The stop-and-wait mechanism for establishing a connection from our Project #3 
    implementation will cause unnecessary waiting and not allow for other connections to be 
    established. To avoid this, we can implement a Terminate request that handles the Closing 
    of a server-to-client connection when a Terminate-Ack has been received. 


  4. _Describe one way in which you would like to improve your design._
>
    In our Project #4 implementation, we would benefit from the use of a 
    forced Close request to immediately handle downed links, rather than relying on 
    a specified retransmission timer window. I believe that we would also benefit 
    from the encapsulation of the PP datagram packets into the IP format header, 
    minimizing the number of bytes allocated to the state handling, which is not a 
    requirement per RFC 1171: Point-to-Point Protocols. 
    
    This avoids a possible overflow and packet loss due to shifted bits or dropped packets. 
    We can support congestion control using a persistent HTTP connection scheme, minimizing 
    the number of state flags passed to verify link quality while pipelining the requests 
    from a single client (by increasing the buffer size).


## References

### Task #1
  * _Mote-to-mote communication_ | [TinyOS Wiki, Stanford](http://tinyos.stanford.edu/tinyos-wiki/index.php/Mote-mote_radio_communication)

### Task #2
  * _Serial communication_ | [TEP 113, Core Working Group](http://www.btnode.ethz.ch/static_docs/tinyos-2.x/html/tep113.html#tep117)_
  * _The Point-to-Point Protocol_ | [RFC 1661, Network Working Group](https://tools.ietf.org/html/rfc1661)

### Task #3
  * _Transmission of Multi-Protocol Datagrams over PPP_ | [RFC 1171, Network Working Group](https://tools.ietf.org/html/rfc1171)
  * _Hypertext Transfer Protocol_ | [RFC 2616, Network Working Group](https://tools.ietf.org/html/rfc2616#ref-26)