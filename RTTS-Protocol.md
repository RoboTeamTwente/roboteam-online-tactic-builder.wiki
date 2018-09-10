# Protocol #

To ensure communication between the client and the simulator a protocol is written.
This document will describe the possible actions in the protocol in which state.

## Javascript connection ##
To create a connection to the the server and communicate with the simulator the following code must be executed.
```
#!javascript

var ws = new WebSocket("ws://localhost:8000/")
ws.onmessage = function(evt){console.log(JSON.parse(evt.data))}
ws.onclose = function(event){console.log(event)}
```

## Protocol action ##

### Starting the simulator ###
To start the simulator the action 'SIM' must be send. In the values a tree must be provided representing the behavior3.
```
#!javascript

ws.send(JSON.stringify({"action": "SIM", "values": { "tree": {}}}))
```