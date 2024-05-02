To change the bot configuration, you need to edit the .env file.

If you don't have any .env file, you can edit sample.env and rename it to .env

# Bot Options
## BOT_LANGUAGE 
Define the language used by the bot.

**Possible Value:** 
- en
- fr

**Default:** BOT_LANGUAGE=fr

## LANGUAGE_DIR
Define where the translations are stored

**e.g.:**  /home/zomboidbot/PzPy/locales

**Default:** LANGUAGE_DIR=""

## SHOW_TIMESTAMP
Show timestamp on discord

**Possible Value:** 
- yes
- no

**Default:** SHOW_TIMESTAMP=no

# Embed for chat (yes/no)
EMBED_CHAT=no

# The token for your discord bot
DISCORD_TOKEN="MTA2NjgwMTg5MjE5MTEwOTE0MA.GYUjHv.nnO1uzJJWRD9t9FrkC2Zb6lRj6XIqS5uVbYYG8"

# The id for the channel you want notifications and chat
# If this is a channel name it will use the first channel it finds
# matching that name, or it can be the discord channel ID which
# you can get by right clicking on the channel -> copy ID
# or from the channel link, e.g: https://discord.com/channels/<server_id>/<channel_id>
CHANNEL="1234982577123885176"

# Set to "True" if you want Admin logs to be sent to the channel below.
# These logs give info about what players are doing and could be useful for server admins
# Defaults to False unless this is set to True
ADMIN_LOGS="False"

# The id for the channel that you want admin/other logs to be sent to
ADMIN_CHANNEL="1235014653059272816"

# The notifications for the above channel
JOINS=True
DISCONNECTS=True
DEATHS=True
PERKS=True
CREATECHAR=True

# RCON Host
RCON_HOST="localhost"

# The password for rcon on the server (used to relay chat from discord to game)
RCON_PASSWORD="IHQit01962"

# The port to use for the rcon connection, default is 27015
RCON_PORT=27015

# Path to Project Zomboid Logs folder
# Leave empty to try default paths
LOGS_PATH="/home/zserver/Zomboid/Logs"

# Path to the project zomboid maps folder
# leave empty to try the default paths
MAPS_PATH=""

# Path to the project zomboid saves folder
# leave empty to try the default paths
# i.e. ~/Zomboid/Saves/Multiplayer/server_name
SAVES_PATH="/home/zserver/Zomboid/Saves/Multiplayer/servertest"
