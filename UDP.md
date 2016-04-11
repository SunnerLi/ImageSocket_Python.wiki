UDP mode 
=====================
In UDP mode, it would create **one** socket to receive image.

Usage
---------------------
The following is the creation of udp socket. It is just like the usual socket create process.
You should create a ImageSocket object at the beginning. Second, you can use it as the usual
udp socket object.
```python
   sock = ImageSocket.ImageSocket()
   sock.socket(socket.AF_INET,socket.SOCK_DGRAM)
```
 </br>
 </br>
 </br>
Other function to send image:
```python
   sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
   sock.bind (("", port))
   img = sock.recvfrom(2000000)
```
Method
------------------------------
The following explain the usage of these function:
* `sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)`       
</br>   
The usage of this function is similar to the usual socket. You can set the socket used again if the
port is in zombie state. As its input argument, you should **import the socket** library too.      
</br>   
</br>   
</br>   
     
* `sock.bind (("", port))`       
</br>   
The usage of this function is similar to the usual socket. You can bind the socket to the particular
**port number**. The **first argument is the local host**. The example show empty that the system would 
determine by itself.      
</br>   
</br>   
</br>   
     
* `img = sock.recvfrom(2000000)`       
</br>   
The usage of this function has a little different to the usual udp socket. The udp socket of this
plugin just return one value. The detail of the image re-assembling had been implemented under the 
project. So the output of the function would return the complete image directly.   
The type of the return image is ndarray (Numpy object).
</br>   
</br>   
</br>   
     
