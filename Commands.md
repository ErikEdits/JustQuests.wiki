# Commands

## For players

| Command | What it does |
|---|---|
| `/quest list [category]` | All quests by category. Locked quests show what they need. |
| `/quest categories` | The categories and how many quests each has |
| `/quest accept <id>` | Start a quest |
| `/quest accept all` | Start every quest you can take now, except team quests and generated quests |
| `/quest abandon <id>` | Drop a quest |
| `/quest autoaccept [on\|off]` | Whether quests start by themselves once they unlock (on by default). Turning it on also takes the quests that are open already |
| `/quest progress` | Your active quests and how far along you are |
| `/quest claim [id]` | Take the rewards of a finished quest. Without an id: all waiting rewards. |
| `/quest submit [id]` | Hand in the items of delivery goals (`submit_item`, 0.6.0). Without an id: every quest that can take some. The quest book and `/quest progress` have a Hand in link for it. |
| `/quest stats` | Your stats |
| `/quest leaderboard` | The server's top 10 |
| `/quest team` | Your team, see [Team Quests](Team-Quests) |
| `/quest team create <name>` | Make a team |
| `/quest team invite <player>` | Invite a player |
| `/quest team accept` | Join after an invite |
| `/quest team leave` | Leave your team |
| `/quest team kick <name>` | Remove a member |
| `/quest discord` | The community Discord invite |
| `/quest discord link <code>` | Link your badges to a Discord: the JustQuests Discord, or with a `P-` code the pack's own Discord, see [Discord Roles](Discord-Roles) |
| `/quest discord unlink` | Remove your links |
| `/quest discord status` | Your links |

Quest ids look like `justquests:mining/iron`. Tab completion suggests them.

## For operators

These need permission level 2, or the node from [Permissions](Permissions).

| Command | What it does |
|---|---|
| `/quest reload` | Reload custom quests and `settings.json` |
| `/quest check [page]` | The problems in the quest files, 8 to a page (since 0.7.2, see [Troubleshooting](Troubleshooting#quest-check)). Operators are also told when they join and after a reload that brings new problems. |
| `/quest fields` | Write the fields a quest doesn't have yet into the quest files now, as `null` (since 0.6.4, see [Writing Quests](Writing-Quests#new-fields-after-an-update)) |
| `/quest mainquests on\|off` | Show or hide the built-in quests |
| `/quest difficulty [easy\|normal\|hard]` | Difficulty of generated quests |
| `/quest reroll` | A new set of generated quests now |
| `/quest generator status` | The generator's state |
| `/quest generator stats` | The generator's statistics |
| `/quest generator preview [n]` | A preview of the next board |
| `/quest generator explain <id>` | How a generated quest was put together |
| `/quest generator release <id>` | Free a generated quest someone has taken |
| `/quest admin view <player>` | A player's progress |
| `/quest admin reset <player> [id]` | Reset a player's progress, or only one quest |
| `/quest admin complete <player> <id>` | Finish a quest for a player |
| `/quest test` | Self-test, which writes `justquests-diagnostics.log` |
| `/quest discord setup <token\|off>` | Connect this pack or server to the JustQuests bot on its own Discord, also from the console (from 0.6.2), see [Discord Roles](Discord-Roles) |

## Only on the plugin

| Command | What it does |
|---|---|
| `/quest`, `/quests`, `/jq` | Open the quest book |
| `/quest help` | List the subcommands |
| `/quest book` | Get a new quest book item |
| `/quest track <id>` | Pin a quest to the boss bar |
| `/quest bossbar` | Hide or show the boss bar for you |
| `/quest goal` | How far the weekly server goal is |
| `/quest npc set [name]` | Operators: make the mob you look at a quest giver |
| `/quest npc remove` | Operators: make it ordinary again |

More in [Server Plugin](Server-Plugin).
