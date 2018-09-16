## The basic function 
The main function of the module is receive requests from the client and send them depending on the type of request. 

## Realisation
Module accept requests from client and depending on the type of request, calls one of the two functions: `def send_planner()` or `def send_3d_scene()` .Each of the functions sends the corresponding request to the _module Planner_ or _module 3d Scene_, respectively. 