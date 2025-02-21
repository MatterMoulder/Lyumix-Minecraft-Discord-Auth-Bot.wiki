# Lyumix Minecraft Discord Auth Bot - Configuration Guide

## Installation

1. Download the latest release of the mod and place it in your Minecraft server's `mods` folder.
2. Start the server once to generate the configuration file at:
   
   server folder/config/lyumix-discord-auth/config.hocon

3. Stop the server before making changes to the config file.

## Configuration (`config.hocon`)

After the first run, open `config.hocon` with a text editor to configure the mod.

### General Settings
```hocon
botToken = "YOUR_DISCORD_BOT_TOKEN"
```
- `botToken` – Set this to your Discord bot token (found in the Discord Developer Portal).

```hocon
serverId = "YOUR_DISCORD_SERVER_ID"
```
- `serverId` – Set this to your Discord server (guild) ID.

---

### Authentication Settings
```hocon
registerChannelId = "REGISTER_CHANNEL_ID"
```
- `registerChannelId` – The ID of the Discord channel where users can register.

```hocon
authRoleId = "AUTHENTICATED_ROLE_ID"
```
- `authRoleId` – The Discord role ID that users will receive upon successful authentication.

```hocon
requireMemberRole = true
```
- `requireMemberRole` – If `true`, users must have a specific role before they can register.

```hocon
memberRoleId = "MEMBER_ROLE_ID"
```
- `memberRoleId` – The ID of the role required to register (only needed if `requireMemberRole` is `true`).

---

### Minecraft Integration
```hocon
whitelistEnabled = true
```
- `whitelistEnabled` – If `true`, only authenticated users can join the Minecraft server.

```hocon
kickUnverified = true
```
- `kickUnverified` – If `true`, players who haven't linked their Discord accounts will be kicked from the server.

```hocon
kickMessage = "You must authenticate with Discord before joining!"
```
- `kickMessage` – The message shown to unverified players when they get kicked.

---

### Logging Settings
```hocon
logLevel = "INFO"
```
- `logLevel` – Change this to `DEBUG` if you need more detailed logs for troubleshooting.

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
- Check if the bot has the `MESSAGE_SEND` and `MANAGE_ROLES` permissions in Discord.
```

### Players are getting kicked
```
- Ensure they have registered with the bot.
- If using `requireMemberRole`, verify they have the correct role.
```