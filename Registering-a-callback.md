# Server side

Registers a callback on server side. Thus the client can request data from the server.
```lua
Register(callbackName: string, callbackHandler: function)
```

### Parameter:
- **callbackName**: The name of the callback to register.
- **callbackHandler**: The function to be executed that returns your values.

The callbackHandler has the following signature:
```lua
function(playerId: string[, ...])
```

### Parameter:
- **playerId**: The source of the executing player.
- **...**: Any additional arguments given from client side that are necessary to the callback.


# Client side

Similar to a ServerCallback but the other way around. The server can request data from a client.
```lua
Register(callbackName: string, callbackHandler: function)
```

### Parameter:
- **callbackName**: The name of the callback to register.
- **callbackHandler**: The function to be executed that returns your values.

The callbackHandler has the following signature:
```lua
function([...])
```

### Parameter:
- **...**: Any arguments given from server side that are necessary to the callback.
