REIGN VOICE — Temporary Voice Rooms

WHAT THIS BOT DOES
- When a member joins the configured Create Voice channel, it creates a temporary voice room in the configured category and moves them into it.
- Deletes a temporary room when it becomes empty.
- Posts the control panel in the temporary voice channel's own chat.
- Owner controls: Lock, Unlock, Limit, Rename, Invite, Block, Transfer, Delete.
- Waiting can be pressed by any member inside that temporary room. It posts a request in the log channel and mentions the staff role. Cooldown: 60 seconds per room.
- Room names use a random, currently unused custom REIGN emoji from the approved screenshot-name list, followed by the owner's bold name. If all approved emojis are already in use, the next room has no emoji prefix rather than reusing one.

SERVER CONFIGURATION
- Temporary voice category: 1585409652403863733
- Create Voice channel: 1585409856918135065
- Staff log channel: 1584951694025031790
- Staff role: 1583461114614644898

INSTALLATION (Windows)
1. Install Python 3.11 or newer.
2. Open CMD in this folder.
3. Run: py -m pip install -r requirements.txt
4. Copy .env.example to .env.
5. Open .env and paste your bot token after DISCORD_TOKEN= . Never share the token.
6. In Discord Developer Portal, enable Server Members Intent.
7. Invite the bot with Manage Channels, Move Members, View Channels, Connect, Send Messages, Embed Links, Read Message History, and Manage Roles (only if needed for your setup).
8. Run: py bot.py

CUSTOM BUTTON EMOJIS
The bot deliberately does not use Unicode emoji fallbacks. It searches the server's custom emojis by these names:
- Lock: lock or Lock
- Unlock: unlock or Unlock
- Limit: limit, users, or member_limit
- Rename: rename, pencil, or edit
- Invite: invites65
- Block: block or ban
- Transfer: Black_crown, a_coroa212, Crown, or Couronne
- Delete: trash or delete
- Waiting: Waiting80

For any missing action emoji, that button still works but appears without an icon. Add a custom server emoji using one of the listed names, then restart the bot. The bot prints a warning for missing button emojis.

ROOM-NAME EMOJIS
The room prefix is selected only from these exact approved names:
Emoji, anime, k_17011, a_coroa212, Black_crown, Crown, Couronne, Flame,
Sizec_Video_Nas_L_Olmu, Black_flame, pepedab, remdance, Cute,
Crystal_Bi_Heart, Hakcan, sparkles, Stars.

IMPORTANT DISPLAY LIMITATIONS
- The bot attempts to put custom emoji markup in voice-channel names. Discord clients may show the markup as text instead of rendering the emoji; channel-name rendering of custom server emojis is not reliable. This is a Discord client/API limitation, not something the bot can guarantee.
- The supplied animated GIF is shown in the panel embed. Discord embeds do not support drawing/overlaying the guide text directly over an externally hosted GIF. The nine guide explanations are therefore readable in the embed description, above the GIF. This package does NOT claim the text is embedded into the GIF frames.

PERMISSIONS / TROUBLESHOOTING
- The bot needs access to the category and Create Voice channel.
- In the voice channel chat, grant View Channel, Send Messages, and Embed Links.
- In the log channel, grant View Channel and Send Messages; allow the bot to mention the staff role.
- Make sure the bot's role is high enough if your server permission setup restricts channel management.
- If a member cannot be moved, check Move Members permission.
- Keep .env private. If the token is exposed, reset it in the Developer Portal.
