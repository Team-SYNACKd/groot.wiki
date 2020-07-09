### TCP Fast open

TCP Fast open(TFO) can be considered as a plugin which helps in reducing the latency while transferring the data between the sender and receiver. So before establishing a connection client and server a TCP-3way handshake is initialised. A typical 3-step process occurs:
* A client sends a SYN to a server.
* The server receives the SYN and sends back a SYN-ACK
* Then the client gets the response and finally sends a ACK back.

Thus a connection is established. But it turns out there are some disadvantages during this process. That is everytime you need to send data, there needs to be an acknowledgement. So this leads to an overhead which delays the website load and delayed data transfer. This is were TFO comes in. 

#### How does TFO resolve this issue and how it works?

One of the main differences is that during the first SYN itself data is sent to the receiver, rather than waiting for the entire process to be done. But the key component in TFO is the TCP Fast open cookie.  TFO either used it to send or receive a TFO cookie. Say the client requests for a cookie in a particular TCP connection, it then uses this for future TCP connection to send data during handshake. This is how client request a TCP cookie:
* The client sends a SYN and requests a cookie.
* The server then generates a cookie and sends it along with SYN-ACK
* The client then stores this cookie for future connection.

After the client has aquired TFO cookie, rest of the process is as follows :

* The client sends a SYN with the cookie.
* The server verifies the cookie and sends the SYN-ACK also accepting the data.
* If the cookie is not valid then only the SYN-ACK gets acknowledged and gets send back as response to client.






