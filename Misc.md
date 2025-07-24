# ClientControls

## `SetStatus`
```lua
  Client.ClientControls:SetStatus("Sup", Enumerator.Status.online, Enumerator.ActivityType.Playing)
-- Sets your clients status
```


# Settings Builder
## `Standard Settings`
```lua
local Raicord = require('./RaiCord')
local Enumerator = Raicord.Enum

local Settings = Raicord.SettingsBuilder.New(BotInfo.Token, {Intents.ALL}) -- all intents
-- Used to help calculate the settings for the bot.

local Client = Raicord.Client.New(Settings)
```

# Enumerators
## `Intents`
```
Used to help calculate what intents you are using for your bot or just use ALL for all of them.
```

## `Status`
```
The activity status of your bot, So if they are online, DND or idle
```

## `MessageFlags`
```
used in the message builder for what message flags a message is using.
```

## `ActivityType`
```
Activity type stuff like playing, listening etc
```