There are a few different ways to request data from the server (or a client). All these functions are explained below.

# Trigger

Triggers a callback on server side with the default timeout (5000ms).
```lua
local [...] = Trigger(callbackName: string[, ...:any])
```

### Parameter:
- **callbackName**: The name of the callback to trigger.
- **...**: The values to be send to the server callback.

### Return values:
- Can be any values returned from the server.


# TriggerWithTimeout

Triggers a callback on server side with a specified timeout.
```lua
local [...] = TriggerWithTimeout(callbackName: string, timeout: integer[, ...:any])
```

### Parameter
- **callbackName**: The name of the callback to trigger.
- **timeout**: The timeout to use during the callback (in milliseconds).
- **...**: The values to be send to the server callback.

### Return values:
- Can be any values returned from the server.


# TriggerAsync

Triggers a callback on server side and executes a specified handler function instead with the default timeout (5000ms).
```lua
TriggerAsync(callbackName: string, handler: function[, ...:any])
```

### Parameter
- **callbackName**: The name of the callback to trigger.
- **handler**: The handler function to execute after a callback with the following signature:
  ```lua
  function([...])
  ```
  ### Parameter:
  - **...**: Any values returned by the server.
- **...**: The values to be send to the server callback.


# TriggerWithTimeoutAsync

Triggers a callback on server side and executes a specified handler function instead with a specified timeout.
```lua
TriggerWithTimeoutAsync(callbackName: string, timeout: integer, handler: function[, ...:any])
```

### Parameter
- **callbackName**: The name of the callback to trigger.
- **timeout**: The timeout to use during the callback (in milliseconds).
- **handler**: The handler function to execute after a callback with the following signature:
  ```lua
  function([...: any])
  ```
  ### Parameter:
  - **...**: Any values returned by the server.
- **...**: The values to be send to the server callback.
