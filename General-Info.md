This example allows to create either Server or Client(s) - but no both at once (however creating `obj_client` while `obj_server` is existing would do it - the only issue would be that both have `Esc` key event, so pressing it destroys both).

## Server

All objects which are needed by server, are inside `Objects > server` Group.

### `obj_server`

Variables used by server:
- `port` - port on which server is created. By default it's taken from macro named `option_port`.
- `buff` - buffer which this object gonna use to create it's data which will be sent to client(s). It's type is `buffer_grow` as every command can sent different amount of data.
- `server` - is id of socket on which we're listening for new connections.
- `clients` - is a `ds_map` in which `key` is an socket id of connected client, and `value` is id of instance of `obj_server_player` which represents it (to help, `obj_server_player` also have it's own `socket` value, so we can use `with(obj_server_player)` to send data to each player, instead of traversing ds_map).

After server is created, Async Network event is listening for incoming connections. Thanks to `var _sock = async_load[? "id"];` we can tell if this event was triggered by GM because someone connected/disconnected, or because we received some data.

If someone is connecting, disconnecting, or server sends data to itself, `_sock` is equal to `socket` - a socket which we created by executing `network_create_server()`.

If `_sock` have different value, it's rather data from already connected client. To ensure, we're checking if that socket is on our clients list:
```gml
if (!ds_map_find_value(clients, _sock) < 0) {
    exit;
}
```

### Commands

If player connected to that socket is found, we can perform further action. Our assumption is that first BYTE (u8, unsigned, so -127 to 127), is an integer, which tells us what we can find in just received data. We're getting that first byte from buffer which contains data received from client (`var _buff`), and using `switch+case` we're executing actions we want.
All variables which we can find in Async Event responsible for receiving user data:
- `var _buff` - buffer in which received data is (GM auto-destroys it at end of event)
- `var _command` - first byte, which is our COMMAND
- `var _p` - instance id of client which uses socket from which we got data
- `buff` - previously created buffer of obj_server, which we're using to write some data, to send back (to current socket player, all players, or all except current one)

## Client

All objects which are needed by server, are inside `Objects > client` Group.

Variables used by client:
- `socket` - id of TCP socket used by client (first free available for GM in such executable, from `0...n`); `-1` means there was error creating socket
- `connect` - id with socket of connection to `ip:port`; `-1` - means there was error connecting
- `timeout` - number of frames since receiving last data from server in Async Networking event (if > 120, then client is destroyed)

Alarm[0] sends current position of current client every X frames (`5` by default).

As we're not creating server here, only socket on which we can get networking data is equal to `socket` variable. `if (_sock == socket)` is added there only for case that client and server would work at same time on same executable (that is possible), as in that case sockets of server and other players could also arise that event (Async Event is raised at same time for all instances, when any data is received, from any socket).

Generally from what I noticed, when Server ends connection, it doesn't sends any data to clients (however it's possible to send command from server to kick all players, and then disconnect after few frames - that's up to you to add). As a result, only `network_type_data` is the only type of data we can receive, but again, to ensure that nothing weird happens, we're checking if it's really that event using `if (_type == network_type_data)`.

Then, same as in server, we're reading first byte (`u8` unsigned number from 8 bits in buffer), which should contain our "command", and then we're making a switch to perform code we want. `timeout` is reset here to 0, to not end session with server as it's still alive.

In case of `COMMAND_PLAYERS_POS` we're searching for `obj_client_remote_player` with socket id equal to server socket id (IMPORTANT! we cannot send data using `obj_client_remote_player.socket` value, it's rather TAG (just equal to server socket) and gives us no clue about remote client, however for sure it's unique and a very low number enough to fit in one byte). If there's no such instance, we're creating one, and we're setting `socket` (our TAG) variable to one got from server.
What's good here is that when we don't get `COMMAND_PLAYERS_POS` for some time, this remote player will be automatically created and when we again get some info, it will be recreated (even if in fact this player was still online on server).
`COMMAND_PING` does nothing, but it's received from server when we're the only player and just resets our `timeout` to 0, as every command does it.
We don't need to ping server back, as we're sending our position every X frames (by default `5`).

## Commands

| Command Name  | Value | When received by Client | When send by Client | When received by Server | When send by Server |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| COMMAND_POSITION  | 1 | - | Current position of client | Update obj_server_player@socket  | - |
| COMMAND_PLAYERS_POS | 2 | - | Current position of client | Update obj_server_player@socket  | - |
| COMMAND_FIRE | 3 | Create bullet created by someone else | Send info when shooting | Someone shoot, resend that info to others | Sends info about received bullet |
| COMMAND_PING | 4 | - | Set timeout to 0 | - | Sent when there's only 1 player to confirm that you're still connected |