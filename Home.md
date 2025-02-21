# Lyumix Minecraft Discord Auth Bot - Configuration Guide

## Installation

1. Download the latest release of the mod and place it in your Minecraft server's `mods` folder.
2. Start the server once to generate the configuration file at:
   
   `server folder/config/lyumix-discord-auth/config.hocon`

3. Stop the server before making changes to the config file.

## Configuration (`config.hocon`)

After the first run, open `config.hocon` with a text editor to configure the mod.

### Database Settings
```hocon
database {
    connection-string = ""
    password = ""
    type = sqlite
    username = ""
}
```
- `connection-string` – The connection string for your database (leave empty for SQLite).
- `password` – Only needed for PostgreSQL.
- `type` – Choose the database type (`mongodb`, `postgresql`, or `sqlite`). SQLite does not require authentication.
- `username` – Only needed for PostgreSQL.

---

### Discord Settings
```hocon
discord {
    allow-user-unlink = true
    bot-token = ""
    discord-server-id = ""
}
```
- `allow-user-unlink` – Allows users to unlink their accounts.
- `bot-token` – Your Discord bot token.
- `discord-server-id` – Leave empty to allow all servers or specify a server ID.

#### How to Get Your Discord Bot Token
1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **New Application** and give your bot a name.
3. Navigate to the **Bot** section and click **Add Bot**.
4. Under **Token**, click **Reset Token** and copy the generated token. (Keep this private!)

#### How to Get Your Server ID
1. In Discord, go to **User Settings** → **Advanced** → Enable **Developer Mode**.
2. Right-click your server icon and select **Copy Server ID**.

#### How to Get Your Role ID
1. Make sure **Developer Mode** is enabled.
2. Go to **Server Settings** → **Roles**.
3. Right-click on the desired role and select **Copy Role ID**.

---

### Login Settings
```hocon
login {
    auto-login-time = 24
    blindness-while-login = true
}
```
- `auto-login-time` – Time in hours users stay logged in automatically (set to `0` to disable).
- `blindness-while-login` – If `true`, unauthenticated users experience blindness in-game.

```hocon
login-timer {
    enabled = true
    first-color = GREEN
    login-time = 60
    second-color = YELLOW
    second-time = 30
    third-color = RED
    third-time = 15
    title = "Time remaining: "
}
```
- `enabled` – Enables the login timeout.
- `first-color` – Timer display color when more than `secondTime` seconds remain.
- `login-time` – Total login time allowed in seconds.
- `second-color` – Display color when between `secondTime` and `thirdTime` seconds remain.
- `second-time` – Time in seconds when the warning color changes.
- `third-color` – Final stage color when under `thirdTime` seconds remain.
- `third-time` – Time in seconds for the final stage.
- `title` – Title displayed during the countdown.

---

## Running the Mod
```
1. Start the Minecraft server after configuring `config.hocon`.
2. Ensure your bot is online in Discord.
3. Players can now authenticate by following the bot's registration instructions.
```

---

## Troubleshooting

### Bot is not online
```
- Make sure the bot token is correct.
- Check if the bot has `MESSAGE_SEND` and `MANAGE_ROLES` permissions in Discord.
```

### Database connection issues
```
- Confirm that the `database.type` is set correctly.
- For PostgreSQL or MongoDB, ensure the connection string, username, and password are correct.
- For SQLite, no additional setup is required.
```

### Players are getting kicked
```
- Ensure they have registered with the bot.
- If using `requireMemberRole`, verify they have the correct role.
```