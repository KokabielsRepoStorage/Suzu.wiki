# Client/SetupIntents
**Parameters** 
intents : 
Array<String>

**Output**
returnIntents : Array<GatewayIntentBits>

**Errors**
Invalid indents
Thrown at : client.ts

## Examples
* `setupIntents(["all"]);`
* `setupIntents(["dm", "bans", "emojis", "guilds", "messagecontent"]);`

## Use
This is used to convert string intents into GatewayIntentBits since if you are like me, I preferred being able to type in the strings instead.

## Intents
all : all intents from discord.js
dmreactions
dmtyping
dm
bans
emojis
integrations
invites
members
guildmessagereactions
guildmessagetyping
guildmessages
guildpresences
scheduledevents
voicestates
webhooks
guilds
messagecontent

## File location (Relative to base dir)
**./src/discord/client.ts**