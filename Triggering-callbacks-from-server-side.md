There are a few different ways to request data from a client. All these functions are explained below.

# Trigger

Triggers a callback on client side with the default timeout (5000ms).
```lua
local [...] = Trigger(callbackName: string, playerId: string[, ...:any])
```

**Parameter:**
- **callbackName**: The name of the callback to trigger.
- **playerId**: The player id (source) of the player to use for the callback.
- **...**: The values to be send to the client callback.

**Return values:**
- Can be any values returned from the client.


# TriggerWithTimeout

Triggers a callback on client side with a specified timeout.
```lua
local [...] = TriggerWithTimeout(callbackName: string, playerId: string, timeout: integer[, ...:any])
```

**Parameter:**
- **callbackName**: The name of the callback to trigger.
- **playerId**: The player id (source) of the player to use for the callback.
- **timeout**: The timeout to use during the callback (in milliseconds).
- **...**: The values to be send to the client callback.

**Return values:**
- Can be any values returned from the client.


# TriggerAsync

Triggers a callback on client side and executes a specified handler function instead with the default timeout (5000ms).
```lua
TriggerAsync(callbackName: string, playerId: string, handler: function[, ...:any])
```

**Parameter:**
- **callbackName**: The name of the callback to trigger.
- **playerId**: The player id (source) of the player to use for the callback.
- **handler**: The handler function to execute after a callback with the following signature:
  ```lua
  function([...])
  ```
  **Parameter:**
  - **...**: Any values returned by the client.
- **...**: The values to be send to the client callback.


# TriggerWithTimeoutAsync

Triggers a callback on client side and executes a specified handler function instead with a specified timeout.
```lua
TriggerWithTimeoutAsync(callbackName: string, playerId: string, timeout: integer, handler: function[, ...:any])
```

**Parameter:**
- **callbackName**: The name of the callback to trigger.
- **playerId**: The player id (source) of the player to use for the callback.
- **timeout**: The timeout to use during the callback (in milliseconds).
- **handler**: The handler function to execute after a callback with the following signature:
  ```lua
  function([...: any])
  ```
  **Parameter:**
  - **...**: Any values returned by the client.
- **...**: The values to be send to the client callback.
