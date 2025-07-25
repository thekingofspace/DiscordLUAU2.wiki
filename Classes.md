Current custom classes for the bot.

# `Client`
## `Properties`
```
Events -- Table containing all client events.
Heartbeat -- Task running the gateway heartbeat loop.
Alive -- Task listening for incoming gateway messages.
Debug -- Boolean flag to enable verbose debug logging.
Requests -- Request handler for REST API calls.
User -- The bot's user object (type: User).
Connection -- WebSocket connection to the Discord gateway.
ClientControls -- Internal client state and control handler.
```

## `Methods`
```
Start -- Connects to the Discord gateway and starts event loops.
Stop -- Stops event loops, closes the connection, and fires the OnStop event.
```

# `Signal`
## `Properties`
```
WasConnected -- Boolean flag set to true once a listener or waiter is registered.
Constructor -- Optional callback to transform Fire arguments.
```

## `Methods`
```
Connect -- Adds a synchronous listener. Fires in order of connection.
ConnectAsync -- Adds an asynchronous listener. Fires all at once with task.spawn.
Wait -- Yields the current thread until the signal fires or an optional timeout expires.
Fire -- Fires the signal, passing arguments to all connected listeners.
AddConstructor -- Adds a function to transform arguments before dispatching.
CreateSignal -- Creates a new signal with its own connections.
CreateReadOnlySignal -- Wraps an existing signal so it can only be listened to, not fired.
```
