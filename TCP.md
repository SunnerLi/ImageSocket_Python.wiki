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
Method
------------------------------
The following explain the usage of these function:
* `sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)`       
</br>   
The usage of this function is similar to the usual socket. You can set the socket used again if the
port is in zombie state. As its input argument, you should import the socket library too.      
</br>   
</br>   
</br>   
     

* `sock.bind (("", port))`       
</br>   
The usage of this function is similar to the usual socket. You can bind the socket to the particular
port number. The first argument is the local host. The example show empty that the system would 
determine by itself.      
</br>   
</br>   
</br>   
     
* `sock.listen(1)`       
</br>   
The usage of this function is similar to the usual socket. You can set the number of request the socket
want to listen at one time.    
</br>   
</br>   
</br>   
     
* `sock.settimeout(20)`       
</br>   
The usage of this function is similar to the usual socket. You can set the socket as non-blocking. The
input is the time to wait. The next function would be conduct until the time out.
</br>   
</br>   
</br>   
     
* `opSock, address = sock.accept()`       
</br>   
The usage of this function is similar to the usual socket. In this plugin, the accept would force to 
set time out that can avoid dumping. In this project, it would set 10 secs as default. After accepting
the connection, it would return working socket. You should use the working socket to receive image.
</br>   
</br>   
</br>   
     
* `img = opSock.recv(2000000)`       
</br>   
The usage of this function is similar to the usual socket. This function would receive the image
from the phone. The image would be re-assemble in the detail of this project. So the output of the
function would return the complete image directly. 
The type of the return image is ndarray (Numpy object).
</br>   
</br>   
</br>   
     
