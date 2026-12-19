# Java TCP sockets

Requires JDK 21. This one-client echo-style lab binds only to loopback; it is not intended for production. The application protocol is one UTF-8 newline-terminated request and response.

Open two terminals in this folder.
```sh
javac TicketServer.java TicketClient.java
java TicketServer
```
In the second:
```sh
java TicketClient
```
Expected client response: `ACK: ticket 101`. Examine the local and remote endpoint printed by both programs. The server exits after one client; restart it for another attempt. Timeouts prevent an indefinite wait.
