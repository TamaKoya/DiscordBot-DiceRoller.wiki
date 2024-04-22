### Step 1 - Create a bot
***
First, we need to create a bot "account". To do so, log in to [Discord Developers Portal here](https://discord.com/developers) with your Discord account.

Once logged in, navigate to `Applications` section and in top-right side you should see a button that says `New Application` - click that and give it a name that you'll recognise.

Now that we have an Appplication that'll serve as a "account" for out bot, move to the `Bot` section using the sidebar on the left side. This is where you can change the avatar, profile banner and its name, if you wish so. What's important here (aside from how our bot will look) is the **Token** - **we'll need that to hook up the code of Dice Roller with the bot**.

Click on `Reset Token` and confirm it by clicking `Yes, do it!`. Once your token is shown **PLEASE copy-paste it down somewhere, like a txt file for example and save it, we'll need that later.** 

***Also please note that this token is NOT meant to be shared with ANYONE, for security reasons. Otherwise bad things may or may not happen to your bot by a malicious third-party, and maybe your Discord account as well.***

In terms of the *Privileged Gateway Intents*, you won't need them.

*Although, if you plan on, or are running a bot, that incorporates the code of this bot alongside other code, then whenever you'll need the Priviledged Gateway Intents or not depends on what that bot is/will be capable of as a whole, and that's not up to me, for that you can refer to the Gateway Intents docs available [here.](https://discord.com/developers/docs/topics/gateway#gateway-intents)*

***

### Step 2 - Inviting bot to your server

Now that we have made a bot, we need to invite it to a server where we want to use it. Adding a bot is actually quite simple.

(If you closed down the Discord Developers Portal, then open it again and select your Application respective to your bot.)

Go to the `OAuth2` section via sidebar on the left, scroll down till you see `OAuth2 URL Generator` - this is what we'll use to make the invite for our bot.

Inside that generator, click on checkbox next to `bot` entry, then below you'll have to choose your Bot's permissions.

If you plan on self-hosting this bot with the code provided as-is, then you'll need to select:

* `Select Messages`
* `Read Message History`
* `Use Slash Commands`

*(If your bot incorporates code of this bot alongside other code, then alongside the options mentioned above, you'll need to select more options, respective to what that bot is supposed to be capable of, and again, that's not up to me)*

Once you've selected the options, you'll see a link below (under `Generated URL`), copy that link. If you're the Administrator of the server, or your role on the server has `Manage Server` permission, then you can paste the link into another tab on your browser and add the bot yourself. Otherwise you'll need to send that link to your server Administrator / whoever has a role with `Manage Server` permission and have them add the bot to the server.

***

### Step 3 - Hook up the code to the bot


