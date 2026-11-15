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

Quest ids look like `justquests:mining/iron`. Tab completion suggests them.

## For operators

These need permission level 2, or the node from [Permissions](Permissions).

| Command | What it does |
|---|---|
| `/quest reload` | Reload custom quests and `settings.json` |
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
