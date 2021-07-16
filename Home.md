# Using dogerbot
To use the bot, simply put the prefix and then a command. To get a list of commands, you can use `list`. To get a brief overview of a command, use `help <command>`. To get a detailed manual for a command, use `man <command>`. I hope you like it! Also, feel free to make GitHub issues for bugs or feature recommendations, or DM/PM me on Discord.

# Invitation
You can invite dogerbot using this link, which uses the minimum required permissions for the bot to function properly, as of July 16, 2021: <https://discord.com/oauth2/authorize?client_id=742737493727772772&scope=bot&permissions=314432>

# Making Commands
Get help on making commands [here](Commands). Contributions are welcome! If you need more help, feel free to contact me on Discord (dogerish#1469).

# Running the Bot
To run the bot, you must clone the repository locally, [create a Discord bot](https://discordpy.readthedocs.io/en/stable/discord.html) if you don't already have one, set up configuration, install dependencies (`npm install` in the repository's folder), and then run `main.js` from the local repository's folder. *As of July 16, 2021, dogerbot requires the [`314432` permissions](https://discordapi.com/permissions.html#314432)*

## Configuring the Bot
 Copy the template (`config/t_cfg.json`) to `config/cfg.json`, and then edit `config/cfg.json` accordingly:
* **token**: Make the token field equal to your bot token gained from creating the Discord bot.
* **prefix**: Fill in the prefix with whatever prefix you want the bot to use. Single or double symbol prefixes are a good choice.
* **rootusers**: Make `rootusers` be a list of Discord user IDs that belong to the users that you want to have full authority over the bot. You should make yourself be the first root user, since that is used for pinging in the case of a bug and is generally prioritized over other root users.
* **dftPres**: The default presence, or status, of the bot. Fill it in as you desire, go [here](https://discord.js.org/#/docs/main/stable/typedef/PresenceData) to see what structure this object should be. If you are using the default configuration, make sure to replace `<prefix>` with the prefix you chose.

Make sure that `config/user/set/` is a valid path and that `config/user/cookie.json` contains `[]`.
