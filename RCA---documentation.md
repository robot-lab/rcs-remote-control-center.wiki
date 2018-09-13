**RCA module architecture**

![Architecture of the RCA module](https://pp.userapi.com/c852220/v852220381/1f79/NuOf5qiGxbE.jpg)

**The basic function**

The main function of the module is taking commands from the _"planner"_ and transmit them to various _"control units"_. Also one of the main functions is to obtain some data from the _"control units"_ and to transmit this information to the _"3d scene"_ to save it and possible use in the system in the future.

**Some notes about realisation**

You should know this module contain two objects: _commonSocket_ and _Switch_
* _commonSocket_ contain a non-blocking socket to communicate with other modules. a non-blocking socket is synchronised by handmade mutex that allow to read or write information
* _commonSocket_ actually use two threads. First thread always try listen socket. Second thread always try to write something.
* _Switch_ is an difficult object that contain a lot of _commonSocket's_ that communicate with _"control units"_ and _"planner"_. _Switch_ monitoring then a _commonSocket_ can read or write some information and change an mutex values.

**Weak spots**
* handmade mutex
* it can contain to much threads...
* non-blocking sockets can make some magic Unfortunately