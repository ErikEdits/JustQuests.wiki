# Discord Roles

Badges can become roles on a Discord server. There are two ways:

- **The JustQuests Discord** (from 0.6.0): everyone can link to the community Discord.
- **Your own Discord** (from 0.6.2): a modpack or a server connects to the JustQuests bot on its own Discord, and the pack's badges become roles there.

A player can be linked to both. `/quest discord status` shows the links, `/quest discord unlink` removes them.

## Your own Discord

### Connect your pack or server

1. Open the [JustQuests panel](https://justquests.erikbestemc-da62f9.workers.dev/panel) and sign in with Discord. You need to be an administrator of your Discord server.
2. Add the bot to your server.
3. Connect your pack: a name, modpack or server, and for a public modpack its Modrinth link. The panel shows a token (`jqp_...`) once. Copy it.
4. Put the token into `config/justquests/discord-pack.json`. A modpack ships this file:

   ```json
   { "token": "jqp_...", "enabled": true }
   ```

   On the [Server Plugin](Server-Plugin) the file is `plugins/JustQuests/discord-pack.json`.

   Or type `/quest discord setup <token>` as an operator or in the console. `/quest discord setup off` turns the connection off.

At the next start the log says `JustQuests Discord pack: connected`. `/quest badges` shows operators whether the bot accepted the pack.

### Players

1. On your Discord, type `/justquests link`. The bot answers with a code like `P-7KQ2XM` (only you see it, it works for 10 minutes).
2. In the game, type `/quest discord link P-7KQ2XM`.

From then on the player's badges of the pack become roles on your Discord. A player who is not on the Discord yet gets a message.

### Badges

- **The pack's own badges** (from a datapack or `custom-quests.json`) go to the Discord's admins in the panel. Approved ones become roles: no rights, not shown separately, directly below the member role.
- **Badges made in the panel** come into the game by themselves. A quest gives them like any badge:

  ```json
  { "type": "justquests:badge", "badge": "mypack:dragon_slayer" }
  ```

- **Cheats:** the Discord's owner decides in the panel whether badges from worlds with cheats count (creative or spectator mode, commands in singleplayer).

### The token

- The token is bound to the pack's **namespaces**: those of its datapack quests and badges. Without a datapack, those of `custom-quests.json` and the quests folder are used.
- The token may be in a published modpack. It only works for that pack.
- With a Modrinth link, the bot checks the published versions for the token. That shows the pack is really yours.
- If you change the namespaces of your pack, reset the binding in the panel. Otherwise the bot refuses the pack.

### What is sent

Nothing without a token. With one:

- at the start: the pack's namespaces and its quest and badge ids
- for players who linked themselves: their Minecraft name and UUID, their badges of the pack, how many quests they finished, and whether they play with cheats

The bot deletes the data of a Discord server 30 days after the bot was removed from it.

## The JustQuests Discord

On the [JustQuests Discord](https://discord.gg/cMTGE9QCja), type `/justquests link`, then `/quest discord link <code>` in the game. Your badges become roles there. Server owners can turn this off with `"discordLink": false` in [Settings](Settings).
