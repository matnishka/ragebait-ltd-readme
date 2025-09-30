# Ragebait LTD 
###### (Uncopyrighted | THIS IS AN UNREGISTERED COMPANY AND NEVER WILL BE)
RbL (Ragebait LTD) an AI that can be added to a Discord server or direct messages, bit of a revival of shapes.inc

**For discord**:
Ragebait LTD or any of bots associated with RbL does not train an AI/different models off of user replies and/or text messages, RbL is **opensourced software** under the Apache license.

# Getting that bad boy set up
## 1. Reading the Terms of Service and Privacy Policy
You need to properly read and agree the RbL ToS (Terms of Service) and the Privacy Policy, Terms of Service can be found [here](https:/ragebait.rf.gd/terms-of-service) (redirects to the ToS webpage), and 
## 1.1. Choosing the AI provider
You must get an API key from one of the specified providers: [Groq](https://console.groq.com/), ChatGPT\
Or maybe in the future: self hosting and/or Ragebait.ltd servers

## 1.2 Creating an account
Link your account to the dashboard service [here](https://ragebait.rf.gd/register)\
Make sure your Discord account is older than a month, and has a proper E-mail and 2FA Authentication.\


## 1.3. Initiating the Bot
Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a **New Application**\
Name your application, then click "Create"\
Open the “Bot” section on the left, then select “Add Bot”\
Confirm when asked by pressing “Yes, do it!”

**Getting the bot token:**\
\
After creating the bot, click “Reset Token” or “Copy” to get your bot token\
**Never share this token publicly, it gives full control over your bot.**\
This what a token should look like:

| Token Part                                          | Example Value                                | Description                         |
|-----------------------------------------------------|-----------------------------------------------|-------------------------------------|
| User ID (Base64)                                | `MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0`             | Encoded Discord user ID             |
| Timestamp & Separator                           | `N0k0kO`                                       | Internal timestamp + delimiter      |
| HMAC Signature                                  | `V3RyQ-C00lT0k3nExpl41nErS`                    | Hashed secret for validation        |
| Full Token (assembled)                          | `MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0.N0k0kO.V3RyQ-C00lT0k3nExpl41nErS` | Complete mock token         |


**Enabling Intents:**\
Scroll down to “Privileged Gateway Intents”\
Enable the following if needed:\
Presence Intent\
Server Members Intent\
Message Content Intent (only if needed)\


**Enabling Permissions:**\
Visit the Installation tab\
Choose preferred Installation Contexts (Guild Install works best)\
Scroll down to Default Install Settings -> Guild Install, add `applications.commands` and `bot` scopes\
Then grant following permissions:\
###### if you will not grant some, expect some features of the AI not to be working properly
- Add Reactions
- Attach Files
- Change Nickname (dashboard stuff)
- Create Polls
- Create private threads
- Create public threads
- Embed Links
- Manage messages (if you want /purge command to clear all bot's messages and related inputs)
- Manage webhooks (for changing the avatar and nickname per message)
- Read message history (for AI context)
- Send messages (for sending messages, duh)
- Send messages in threads
- Send TTS messages (if you want to have text to speech)
- Use external emojis
- View channels
\

**Inviting the bot:**\
Scroll up back again until you see **Install Link**\
Click that madman Copy button and paste the URL in your browser to invite the bot to your server
\

**After that, your bot should appear in your server**
## 2 Prompting and creating the bot
Since you already registered an account and read (hopefully) the [RbL ToS](https://ragebait.rf.gd/terms-of-service), you should already be in the dashboard, if you closed the page, you can go [here](https://ragebait.rf.gd/dashboard) to get to the dashboard, it should automatically login\
If the website does not load/gives a 404 error, the website is down (duh) try again or again later

Go to the dashboard, press [+ NEW] or [+] for mobile users and you should see a lot of stuff, don't worry it's really simple.\
First, What do you want the bot to be? Like what name, character and other, think of it like c.ai (Character.ai) when you're creating a character
## 2.1 Configuring
\
Now you gotta configure it, the first thing you should see at the top is **"Discord Bot Token"**,\
\
Below that you could see a checkbox labeled **"Allow discovery?"** this would allow other people to discover your character\
\
**Short description**: A short description for the AI\
\
**Prompting**: **WARNING, THIS PART IS REALLY, REALLY HARD, ESPECIALLY WHEN YOU'RE NOT CREATIVE**, anyways, what you wanna do for a basic ragebaiting bot is something like this:
```cs
You are a male. You live and were born in Poland, but only speak English.
Always answer with ragebaits so dumb the cosmos logged out.
Goal: confuse user so much their brains disable
Keep it short, preferably under ~200 characters, but not too short, no newlines.
```
\
**Behaviour Samples**: You will add a few short dialogs between a User and the Assistant here for the AI to get reference from
You can configure this however you want to, prompting is really hard, you can also make it a special assistant, as you could see, the minumum characters is 1000 and the maximum prompting length is 10000 characters to prevent shitty ragebait characters.\
If the bot is inactive for 7 days or longer then the bot is deleted off the face of earth, The prompting can be sent back to you if you got the ID of the bot and you own the bot (linked to your discord account)\
\
Now more configuring!\
This is pretty much the last step, **Do you agree to the terms of service**, it is adviced that you read them, but if you don't that's fine i guess. You also need to get the id of the character/ragebaiter and send it somewhere or save it on a piece of paper

# 3 Testing the bot
The bot should come online, if it doesn't, check if you pasted the right Token (you will need to remove the bot from the [dashboard](https://ragebait.rf.gd/dashboard)) or check the status [here](https://ragebait.rf.gd/status)\
If the bot came online and it's quote on quote "playing" ragebait.ltd then you succesfully did it! (well almost.)
# 3.1 Commands
The bot comes with a lot of commands integrated, for example /set-channel to set the channel where the bot can read messages, /addrole to add a role to reset the memory of the bot or change the channel, administrator perms already have this.
# 3.2 Talking with the bot
There are also some commands everyone can use, for example ``<c`` to continue the chat or ``.`` to continue the chat, or basically continuing the conversation

Your ragebait should already be talkable with, also your prompting description.
# 4 The End
You should backup the token, discord channel, RbLB id (Ragebait LTD Bot), if there are any issues, please mail [misko](mailto:office.misko@gmail.com) or add a issue on the github repository, or you could dm me on discord
