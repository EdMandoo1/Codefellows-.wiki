[What is a Port Scanner and How does it work?](https://www.varonis.com/blog/port-scanning-techniques/)

### What is a port? A port is a virtual location where networking communication starts and ends. 
- To me, it is like a virtual door to direct specific traffic. Channels to organize data flow. 
### What does a port scanner send to a port to check the current status? 
- It sends a TCP or UDP network packet and asks the port about its current status. 
### When a port scanner sends a request to connect, what are the three possible responses?
- Open, Accepted: The computer responds and asks if there is anything it can do for you.
- Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
- Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.

###  What is the difference between TCP and UDP?
- Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
- UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

* Telnet - Port 23 - If you need to get a console screen from a remote device, this allows you to connect to that device remotely, and you’re able to view information on the single terminal screen. ## Not encrypted ##
* SSH - Port 22 - 
* DNS - Port 53 -
* SMTP - Port 25 -
* HTTP - Port 80 - 
* HTTPS - Port 443 - 
* RDP - Port 3389 -
* Ping - No specific port - ICMP