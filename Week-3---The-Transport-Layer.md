## L5 - The Transport Layer

### Overview
+ Transport Layer receives message from Application Layer
+ Once received, the message will be split into segments
+ Segments will be passed to the Network Layer
+ two very common Transport Layer: _Transfer Control Protocol_ and _User Datagram Protocol_

**Interface**
+ to Application Layer: abstract datagram or stream socket
+ to Network Layer: low-level (raw) socket

**Ports and Multiplexing**
+ to address a remote service, the following has to be known
    - IP Address: identifies the host
    - Port number: identifies the process that is listening (one process can use multiple ports)
    - transport layer protocol that is being used
+ the sender can choose and arbitrary source port
+ Port numbers are 16-bit (0-65535)
+ System ports = 0-1023, most standard protocols
    - On Linux, only root can create sockets in these ports
    - examples are; ssh=22, telnet=23, http:80, NTP:123
+ Registered ports = 1024-49151 (for user applications)
+ Ephemeral ports = 49152-65535
    - automatically assigned by applications
    - on linux: 32768-65535

### User Datagram Protocol

**Overview**
+ enables no-frills transport
+ contains bare minimum:
    - source
    - destination
    - length
    - checksum

**Header Structure**

![UDP Header](http://flylib.com/books/3/223/1/html/2/files/11fig02.gif)

**'Connection-less Communication**
+ when listening server handles 2 client
    - the transport layer passes datagram to process using dest. port
    - Applications will then de-multiplex based on _source_ IP/port
+ good for broadcasting

**UDP Checksums**
+ detect transmission errors within a segment
+ to compute checksum:
    - UDP segment is interpreted as 16-bit unsigned integers array (include header apart from the checksum field)
    - all values are added together, and a carry is wrapped arround
    - checksum - one's complement (XOR with 0xFFFF)
    - e.g. 1200 + A75E = B95E, with carry B95E + 2 = B960
    - complement B960 XOR FFFF = 469F
+ this checksum method is easy to implement 40 years ago

**Loss and Reordering**
+ excerpt reliability: 98.5%; not really influenced by length
+ excerpt ordering: a lot of packet is out-of-order, and if those are dropped, only 50% packet received

**RTPv1: ACK/NAK**
+ sending ACK(acknowledgement) or NAK(negative acknowledgement)
    - receiver will validate checksum
    - receiver sends ACK if valid checksum, NAK otherwise
+ if senders receive ACK, send next packet, if NAK send last segment 
+ affects throughput as NAK is sent in addition to ACK as well as waiting for response (idle waiting)
+ corruption of NAK:
    - if timeout is too short, some NAK for packet i will be received after sender receives i+i
    - which means sender will see it as NAK for packet i+1

**RTPv2: Pipelining**
+ use explicit ACK with timeout at sender
+ send multiple segments while waiting for ACK
+ each ACK contains segment ID: trade-off ID size vs no. of segment in pipeline
    - allows resending of exact segment (regardless of ACK receive order)
    - if many ACK are outstanding, sender could start sending less data

**UDP Efficiency**
+ efficient rate R=|m|/|f|
    - |m| length of payload
    - |f| length of segment
+ UDP has very low (8byte) overhead
    - for 56k byte payload, R = 0.999
    - but if we cannot recover from one error, R=0

**Re-ordering**
+ segment IDs allow reordering, easier to have it in sequence
+ this can also handle resending of segment

**Cumulative ACK**
+ send 1 ACK for several segments

**Selective Repeat**
+ up to _n_ packet can be un-ACK'ed by sender
+ each packet is ACK'ed individually (including out-of-orders)
+ each sent packet has its own timer for timeout

**Go-Back-N**
+ sender can have up to _n_ un-ACK'ed segments in pipeline
+ receiver only sends cumulative ACK (not out-of-orders)
+ sender has timeout for the oldest un-ACK'ed segment
+ when timeout, all un-ACK'ed segments are retransmitted
+ consideration: window size


## L6 - Transfer Control Protocol

### Overview
+ Streaming potocol: it provides continuous connection between single sender & receiver
+ uses _initial handshakes_ to set up connection
+ Pipelined cumulative ACKs, based on _flow_ and _congestion control_
+ sender adapt the speed/rate to receiver's buffer size
    - flow control: prevents overflow
    - congestion control: if multiple device pours data, this is to prevent network congestion
+ duplex connection: two-way
    - 'if i were to send acknowledgement anyway, might as well mount more data into it for 2-way'

### Header Structure
![TCP Header](https://systemstechblog.files.wordpress.com/2011/02/tcpheader.jpg)

**the 16 _diverse flags_ field**
+ header length (due to variable length option)
+ unused bits
+ urgent flag (generally not used)
+ ACK flag
+ push flag (generally not used)
+ RST, SYN (synchro), FIN (finish) for connection management e.g. handshaking

**Acknowledgement in TCP**
+ Segment number is incremented by _Byte size_ of data payload
+ therefore ACK number is also referring to expected next segment