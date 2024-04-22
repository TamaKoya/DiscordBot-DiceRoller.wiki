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

For this part, I ***strongly*** recommend using actual IDE that works with Python, as it'll make it so, ***so*** much easier. My recommendations are **PyCharm** from Jetbrains (the free Community Edition is enough), or **Visual Studio Code** with Python extension (also free, more lightweight that PyCharm but needs a bit of getting used to). 

Personally I use PyCharm, and that's what I'll be using here, for folks with Visual Studio Code, the process will be pretty simillar.

If you haven't done it already, download the repo as a **.zip** archive file by going to the main page of this repository, clicking the green button `Code` and selecting `Download ZIP` option.

Once downloaded, you can either have the file open in software that you use for archives (7-zip, WinRAR, or whatever you use) or extract it to place of your choice, for example your Desktop. Your call.

Open PyCharm, and create a new Python project by clicking `New Project`. 
* In name you can put any name that you'll recognise as your bot. 
* Location is also up to your choice.
* We do **not** need a Git repository, nor main.py welcome script
* Interpreter type: `Project venv`
* Python version: This project uses Python **3.11.4**, and this guide assumes you've already installed it beforehand, if you haven't done it already, then close down PyCharm and install Python on your machine. I suggest going with specified version instead of newer version, as the newer versions may or may have made changes that could render the code unusable.

After selecting all of that, click `Create`, and you'll be greeted with a new window - window of your project.

Now that we have a open project, we need to put there the files from this repo. To do so, right click on the left panel with files and folders and select `Open in` > `Explorer`. It'll bring up your file explorer in the location of your project. 

Extract the files from zip file to this place, **but make sure it's NOT inside venv folder**. Go into the extracted folder and find a `.txt` file called `requirements.txt` - move it 1 folder above, so it's located alongside the `venv` folder and the folder from archive.

If you've done it correctly then you should have 2 folders and `requirements.txt` file (3 if you count in the `.idea` folder that's made by PyCharm`) - `venv` and the folder with files from this repo.

If that's the case then go back to PyCharm and now you should see the folder on the left panel and files within it. Open `main.py`

*If PyCharm asks about the project not having a "interpreter" then select the option to use Python (3.11).*

Now we need to install the needed packages to make it actually work. For that we'll use the built-in **Terminal**. In bottom-left side of the window, you'll find a Terminal button (don't mistake it with Python Console, that's a different thing). Alternatively you can use a shortcut to open Terminal - `ALT + F12`.

In that Terminal you should see a line that says `(venv) PS <your project location>`. Now we need to run a command to install the needed packages. To make it easier, we'll use the `requirements.txt`, that we moved before. In terminal run this command: `pip install -r requirements.txt`. If you placed the requirements.txt in correct place, the command will start downloading and installing a bunch of packages that'll be needed to run the bot, wait until the installation of the packages are done.

Once we've got the needed packages in place, there's only 2 small things left - your server's ID and the token we've gotten before.

In `main.py` there'll be line that says `server_id = [YOUR_SERVER_ID]`. We need to replace `YOUR_SERVER_ID` with the id of the server where the bot is located. To get it, enable **Developer Mode** in your Discord's client - `Settings` > `Advanced` > `Developer Mode`, then right click your server and you should see a new option called `Copy Server ID` - it's that. Replace the `YOUR_SERVER_ID` with the copied ID and that's it. **Make sure it's within the brackets `[ ]`, it's necessary.**

For token we'll need to make a new file. In PyCharm, locate the folder with files from this repo on the left panel, right click it and select `New` > `File`. Name it `.env` (it has to be this name!). Inside that `.env` type `TOKEN=your_bots_token` where `your_bots_token` is the token you've saved from Discord Developer Panel

***

### Step 4 - Running the bot

After all this work on setting up the bot, it's time to (finally) run it! *And hope it won't break down for whatever the reason...*

If you followed every step, then all we need to do to run the bot, is to find `main.py` file in left panel, and select `Run 'main'`.

If everything is as it should be, then in the bottom output panel, you'll see a message that says `BOT ONLINE!` - if that's the case then...

**Congratulations, you've successfully installed Dice Roller bot** 👏 👏 

Now you can try running the commands listed under `How to use the bot` section in main README.md file (description of the repository) and see if everything works as it should.

