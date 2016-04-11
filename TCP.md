TCP mode 
=====================
In TCP mode, it would create one socket to receive image.

Usage
---------------------
The following is the creation of tcp socket. It is just like the usual socket create process.
You should create a ImageSocket object at the beginning. Second, you can use it as the usual
tcp socket object.
```python
   sock = ImageSocket.ImageSocket()
   sock.socket(socket.AF_INET, socket.SOCK_STREAM)
```
 </br>
 </br>
 </br>
Other function to send image:
```python
   sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
   sock.bind (("", port))
   sock.listen(1)
   sock.settimeout(20)
   opSock, address = sock.accept()
   img = opSock.recv(2000000)
```