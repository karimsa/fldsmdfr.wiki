Under the hood, fldsmdfr uses datagram sockets for networking which are, by design, connectionless. However, some level of connection-like support is required for certain features such as for perfect-forward-secrecy in key exchanges or for communication outside of sending sensory data.

### Time-to-Live (TTL)

To handle this, fldsmdfr uses a TTL value (in milliseconds) which is the maximum span of time between two data packets. If there is a delay longer than the TTL after a data packet, the connection is declared as dropped and the key pair for the current session expires.