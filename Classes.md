Current custom classes for the bot.

# `Client`
```
Events -- All the clients events.

Heartbeat -- AI for handling the gateway heartbeat.

Alive -- The constant AI for the bot.

Debug -- Logs every event.

Debug -- Logs every event.

Requests -- The clients event handler.

User-- The bots user object, Refer to user type.

Connection -- the bots gateway

Start -- Starts the bot.

Stop-- Stops and bot and invokes the onstop event.
```

# `Signal`

```
Connect -- Adds a synchronous listener. Fires in order of connection.

ConnectAsync -- Adds an asynchronous listener. Fires all at once with task.spawn.

Wait -- Yields the current thread until the signal fires or an optional timeout expires.

Fire -- Fires the signal, passing arguments to all connected listeners.

AddConstructor -- Adds a function to transform arguments before dispatching.

WasConnected -- Boolean flag set to true once a listener or waiter is registered.

CreateSignal -- Creates a new signal with its own connections.

CreateReadOnlySignal -- Wraps an existing signal so it can only be listened to, not fired.

Constructor -- Optional callback to transform Fire arguments.
```
