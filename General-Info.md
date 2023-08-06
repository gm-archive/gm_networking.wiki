This example allows to create either Server or Client(s) - but no both at once (however creating `obj_client` while `obj_server` is existing would do it - the only issue would be that both have `Esc` key event, so pressing it destroys both).

## Server

All objects which are needed by server, are inside `Objects > server` Group.

Variables used by server:
`port` - port on which server is created. By default it's taken from macro named `option_port`.
`buff` - buffer which this object gonna use to create it's data which will be sent to client(s). It's type is `buffer_grow` as every command can sent different amount of data.
`server` - is id of socket on which we're listening for new connections.
`clients` - is a `ds_map` in which `key` is an socket id of connected client, and `value` is id of instance of `obj_server_player` which represents it (to help, `obj_server_player` also have it's own `socket` value, so we can use `with(obj_server_player)` to send data to each player, instead of traversing ds_map).

## Client

All objects which are needed by server, are inside `Objects > client` Group.

