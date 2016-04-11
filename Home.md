Python ImageSocket Plugin
=====================
[![Packagist](https://img.shields.io/packagist/l/doctrine/orm.svg?maxAge=2592000)]()
[![Packagist](https://img.shields.io/badge/Develope-0.0.1-brightgreen.svg)]()</br>   
The python plugin to receive the image socket

Abstract
---------------------
This project provide a new class `ImageSocket`. As the usual, you can easily receive the string.
But It's not easy to receive the image with a few code. On the linux platform, GNU provide 
TCP & UDP two WiFi method to pass information. This project build a basic API that the developer
can receive the image in a easy way!

Motivation
---------------------
It's wild to use RTP to transfer the video streaming. There's some situation that the phone would
transfer the image to PC. The computation of phone is weaker than the PC. This project use this property
to receive the image and reassemble.    
There are other projects that do the similar things. (For example: PC to android or Android to Android)
So this project wouldn't implement these direction now.

- [Get Start](https://github.com/SunnerLi/ImageSocket_Android/wiki/Get-Start)

The following page introduce the two mode transfer:
- [TCP](https://github.com/SunnerLi/ImageSocket_Android/wiki/TCP)
- [UDP](https://github.com/SunnerLi/ImageSocket_Android/wiki/UDP)


The implementation rule is very important !!!
- [Implementation Rule](https://github.com/SunnerLi/ImageSocket_Android/wiki/Implementation-Rule)