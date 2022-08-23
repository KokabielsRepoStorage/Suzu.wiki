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
setupIntents(["all"]);
setupIntents(["dm", "bans", "emojis", "guilds", "messagecontent"]);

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

## File code
Client.ts/setupintents

export function setupIntents(intents : Array<string>) {
    //? Creating the return intents array.
    var returnIntents : Array<GatewayIntentBits> = [];
    
    //? Checking if the user sent the function intents
    if(intents == []) {
        console.warn("No intents were given. Setting intents to 'ALL'");
        intents = ['ALL'];
    }

    //? Going throught the intents
    for(var i        if(intents[i].toLowerCase() == 'voicestates') {
            returnIntents.push(GatewayIntentBits.GuildVoiceStates);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'webhooks') {
            returnIntents.push(GatewayIntentBits.GuildWebhooks);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'guilds') {
            returnIntents.push(GatewayIntentBits.Guilds);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'messagecontent') {
            returnIntents.push(GatewayIntentBits.MessageContent);  
            continue;    
        }

        throw new Error("Invalid intents.");
    }
} = 0; i < intents.length; i++) {
        //? If the user sent the all intents, or the code set it to all.
        if(intents[i].toLowerCase() == 'all') {
            returnIntents.push(GatewayIntentBits.DirectMessageReactions);
            returnIntents.push(GatewayIntentBits.DirectMessageTyping);
            returnIntents.push(GatewayIntentBits.DirectMessages);
                if(intents[i].toLowerCase() == 'guilds') {
            returnIntents.push(GatewayIntentBits.Guilds);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'messagecontent') {
            returnIntents.push(GatewayIntentBits.MessageContent);  
            continue;    
        }

        throw new Error("Invalid intents.");
    }
}
  returnIntents.push(GatewayIntentBits.GuildBans);
            returnIntents.push(GatewayIntentBits.GuildEmojisAndStickers);
            returnIntents.push(GatewayIntentBits.GuildIntegrations);
            returnIntents.push(GatewayIntentBits.GuildInvites);
            returnIntents.push(GatewayIntentBits.GuildMembers);
            returnIntents.push(GatewayIntentBits.GuildMessageReactions);
            returnIntents.push(GatewayIntentBits.GuildMessageTyping);
            returnIntents.push(GatewayIntentBits.GuildMessages);
            returnIntents.push(GatewayIntentBits.GuildPresences);
            returnIntents.push(GatewayIntentBits.GuildScheduledEvents);
            returnIntents.push(GatewayIntentBits.GuildVoiceStates);
            returnIntents.push(GatewayIntentBits.GuildScheduledEvents);
            continue;    
        }

        if(intents[i].toLowerCase() == 'dmreactions') {
            returnIntents.push(GatewayIntentBits.DirectMessageReactions);
            continue;
        }

        if(intents[i].toLowerCase() == 'dmtyping') {
            returnIntents.push(GatewayIntentBits.DirectMessageTyping);
            continue;
        }

        if(intents[i].toLowerCase() == 'dm') {
            returnIntents.push(GatewayIntentBits.DirectMessages);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'bans') {
            returnIntents.push(GatewayIntentBits.GuildBans);    
            continue;  
        }

        if(intents[i].toLowerCase() == 'emojis') {
            returnIntents.push(GatewayIntentBits.GuildEmojisAndStickers);    
            continue;  
        }

        if(intents[i].toLowerCase() == 'integrations') {
            returnIntents.push(GatewayIntentBits.GuildIntegrations);    
            continue;  
        }

        if(intents[i].toLowerCase() == 'invites') {
            returnIntents.push(GatewayIntentBits.GuildInvites);    
            continue;  
        }

        if(intents[i].toLowerCase() == 'members') {
            returnIntents.push(GatewayIntentBits.GuildMembers);   
            continue;   
        }

        if(intents[i].toLowerCase() == 'guildmessagereactions') {
            returnIntents.push(GatewayIntentBits.GuildMessageReactions);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'guildmessagetyping') {
            returnIntents.push(GatewayIntentBits.GuildMessageTyping);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'guildmessages') {
            returnIntents.push(GatewayIntentBits.GuildMessages);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'guildpresences') {
            returnIntents.push(GatewayIntentBits.GuildPresences);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'scheduledevents') {
            returnIntents.push(GatewayIntentBits.GuildScheduledEvents);  
            continue;    
        }
        if(intents[i].toLowerCase() == 'voicestates') {
            returnIntents.push(GatewayIntentBits.GuildVoiceStates);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'webhooks') {
            returnIntents.push(GatewayIntentBits.GuildWebhooks);  
            continue;    
        }
        if(intents[i].toLowerCase() == 'voicestates') {
            returnIntents.push(GatewayIntentBits.GuildVoiceStates);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'webhooks') {
            returnIntents.push(GatewayIntentBits.GuildWebhooks);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'guilds') {
            returnIntents.push(GatewayIntentBits.Guilds);  
            continue;    
        }

        if(intents[i].toLowerCase() == 'messagecontent') {
            returnIntents.push(GatewayIntentBits.MessageContent);  
            continue;    
        }

        throw new Error("Invalid intents.");
    }
}`