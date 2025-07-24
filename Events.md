Once you have your client, you can access events using [YOUR CLIENT].Events.

All events will pass their raw data as the last argument, but some events may also include additional data. The raw data is always the final value in the argument list.


# `OnReady`
```lua
Client.Events.OnReady:Connect(function(Data)
    while not Client.User do
        task.wait()
    end -- Setting user is not instant so you can add this to make sure things are loaded.

    print(Client.User.Display_Name, "Is online!")

    Client.ClientControls:SetStatus("Sup", Enumerator.Status.online, Enumerator.ActivityType.Playing)
end)
```

# `Heartbeat`
```lua
Client.Events.Heartbeat:Connect(function()
-- not sure what you would do with this but on bot heartbeat you can do stuff :)
end)
```

# `OnStop`
```lua
Client.Events.OnStop:Connect(function()
-- Only triggers when the bot is stopped via the Stop() function
end)
```

# `OnMessage`
```lua
Client.Events.OnMessage:Connect(function(Message:Raicord.Message, Author:Raicord.User, Channel:string, Data)
-- This is invoked anytime A message is sent.
end)
```

# `PresenceUpdated`
```lua
Client.Events.PresenceUpdated:Connect(function(Author:Raicord.User, Data)
-- Invoked on any presence updates for users.
end)
```

# `Undefined`
```lua
Client.Events.Undefined:Connect(function(Event:string, Data)
    FS.writeFile("./Storage/" .. Event .. ".json", Serde.encode("json", Data, true))
-- this is a special function. Since I can not always updated any events I havent added can be tracked here via undefined. It will pass the event name and any data included. In this example I write to a file with the passed data so I can inspect it.
end)
```