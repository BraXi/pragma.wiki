# Level callbacks
`void main()` 

Called during server initialization, after map has been loaded and entities in a map were spawned.
***

`void StartFrame()` 

Called at the beginning of server's frame before all client and entity logic is run.
***

`void EndFrame()` 

Called t the end of each server frame after all logic has been run.
***

`void ClientBeginServerFrame()` 

This will be called once for each server frame for each client, before running any other entities in the world. `self` is the player entity.
***

# Client callbacks
`void ClientEndServerFrame() ` 

This will be called once for each server frame for each client, at the end of frame. `self` is the player entity.
***

`void ClientThink()` 

This will be called multiple times per server frame for each received client command. `self` is the player entity.
***

`void ClientBegin()`

Called when a client has finished connecting, and is ready to be placed into the game.
This will happen every level load and thus also when server changes map. `self` is the player entity.
***

`float ClientConnect()`

Called when a player begins connecting to the server.
Server progs can refuse entrance to a client by returning `false`. If client is to be allowed to join this must return `true`
If the client is allowed, the connection process will continue and eventually get to `ClientBegin()`
Changing levels will NOT cause this to be called again, but loadgames will. `self` is the player entity.
***

`void ClientDisconnect()`

Called when a player drops from the server.
Will not be called between levels. `self` is the player entity.
***

`float ClientCommand()`

This is called when client sends command to server.
The progs can issue `argc()` and `argv()` commands to get the rest of the parameters.
Note that commands in engine like `say` or `say_team` have priority over this.. the `ClientCommand` is called if command doesn't exist in engine's C code.
Return `true` if progs handle given command thus the engine will do nothing else with it, `false` usually means we should print to chat. `self` is the player entity.