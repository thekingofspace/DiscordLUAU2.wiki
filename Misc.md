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

# MessageBuilder

## `new`

```lua
local builder = MessageBuilder.new()
-- Creates a new MessageBuilder instance with default empty content, no embeds, no components,
-- no TTS, no flags, and default allowed mentions (users, roles, everyone).
```

## `setContent`

```lua
builder:setContent("Hello, world!")
-- Sets the message content text.
```

## `setTTS`

```lua
builder:setTTS(true)
-- Enables or disables text-to-speech for the message.
```

## `setFlags`

```lua
builder:setFlags(MessageFlags.Ephemeral)
-- Sets message flags, such as ephemeral or others defined in MessageFlags enumerator.
```

## `addEmbed`

```lua
builder:addEmbed(embedTable)
-- Adds an embed object to the message.
```

## `addComponent`

```lua
builder:addComponent(componentTable)
-- Adds a single component (e.g., button, select menu) to the message.
```

## `addComponents`

```lua
builder:addComponents({component1, component2})
-- Adds multiple components to the message.
```

## `setPayload`

```lua
builder:setPayload(customPayloadTable)
-- Overwrites the entire message payload with a custom table.
```

## `replyTo`

```lua
builder:replyTo(messageId, shouldPing)
-- Sets the message to reply to a specific message ID.
-- If shouldPing is true, mentions the user; if false, disables mention.
```

## `build`

```lua
local payload = builder:build()
-- Returns the final message payload table ready to be sent.
```

# EmbedBuilder

## `new`

```lua
local embed = EmbedBuilder.new()
-- Creates a new EmbedBuilder instance with empty fields.
```

## `SetTitle`

```lua
embed:SetTitle("Embed Title")
-- Sets the embed’s title text.
```

## `SetDescription`

```lua
embed:SetDescription("This is a description.")
-- Sets the embed’s description text.
```

## `SetColor`

```lua
embed:SetColor("#7289da")
-- Sets the embed color.
-- Accepts either a hex string ("#RRGGBB") or a Color3 object.
```

## `SetTimestamp`

```lua
embed:SetTimestamp("2025-07-25T00:00:00Z")
-- Sets the ISO8601 timestamp for the embed.
-- If omitted, defaults to the current time.
```

## `AddField`

```lua
embed:AddField("Field Name", "Field Value", true)
-- Adds a field to the embed.
-- Third parameter (optional) sets inline to true or false (default false).
```

## `SetFooter`

```lua
embed:SetFooter("Footer text", "https://example.com/icon.png")
-- Sets footer text and optional icon URL.
```

## `SetAuthor`

```lua
embed:SetAuthor("Author Name", "https://example.com/icon.png", "https://example.com")
-- Sets author name, optional icon URL, and optional URL.
```

## `SetImage`

```lua
embed:SetImage("https://example.com/image.png")
-- Sets the main embed image URL.
```

## `SetThumbnail`

```lua
embed:SetThumbnail("https://example.com/thumb.png")
-- Sets the embed thumbnail image URL.
```

## `Build`

```lua
local finalEmbed = embed:Build()
-- Returns the finalized embed table, ready to be sent with a message.
```


