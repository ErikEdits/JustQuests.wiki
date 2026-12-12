# Server Plugin

JustQuests also comes as a plugin for Bukkit, Spigot, Paper, Purpur, Leaf, Leaves and Folia. Players join with a normal vanilla client and install nothing.

## Installation

Since 0.6.1 there is one jar for each kind of server and range of versions: `JustQuests-plugin-<type>-<range>-<version>.jar`.

| Server type | `<type>` |
|---|---|
| Bukkit (CraftBukkit) | `bukkit` (brings the chat components plain Bukkit lacks) |
| Spigot | `spigot` |
| Paper | `paper` |
| Purpur | `purpur` |
| Leaf | `leaf` |
| Leaves | `leaves` |
| Folia | `folia` (runs on Folia's region threads) |

| Server version | `<range>` | Java |
|---|---|---|
| 1.19 – 1.20.6 | `1.19` | 17 or newer |
| 1.21 – 1.21.11 | `1.21` | 21 or newer |
| 26.1 – 26.3 | `26.1` | 25 |

For example, a Purpur 1.21.11 server takes `JustQuests-plugin-purpur-1.21-<version>.jar`.

1. Put the jar for your server type and version into the `plugins` folder and start the server. The console names the server type; a jar for another type or range says which one to take.
2. New players get a **quest book**. They right-click it, or type `/quest`, `/quests` or `/jq`. `/quest book` gives a new one.

## What is the same as the mod

The 25 built-in quests, the quest format, all objective and reward types (except the Farmer's Delight goals, which need the mod), claiming and reward choices, prerequisites, repeatable quests, team quests, the commands, the permission nodes and the five languages. Datapack quests in the world's `datapacks` folder work unchanged.

## What is different

- **The quest book is a chest menu.** The start page has your stats, the quests by status and by category. A click opens a quest with its goals, rewards and the Accept, Abandon or Claim button. A reward choice is picked by clicking the option. Shift-click in a list accepts a quest right away.
- **The tracker is a boss bar** with the pinned quest, or the first active one, and its progress. Pin a quest on its page or with `/quest track <id>`. `/quest bossbar` or the button on the start page hides it for you.
- **Progress shows above the hotbar**, for example "Mine 16x Stone (12/16)".

## The server generator

The plugin has the [quest generator](Generated-Quests) too, built out for servers. Everything is set in the `generator:` section of `config.yml`. [Quest chains](Generated-Quests#quest-chains) come on the board too; `questChains: false` turns them off.

- **The board** (first come, first served) grows with the server: `baseQuests` plus one quest per `perPlayers` players who played in the last 7 days, up to `maxQuests`.
- **Personal quests:** every player gets their own quests each day (3 by default), which only they see. They follow the player's own progress, so Nether quests only come once *they* have been to the Nether.
- **Weekly quests:** harder, longer quests for everyone, new each week. Each player can do each one once. They have valuable loot on top.
- **Server goal:** one goal per week that everyone works on together, for example "mine 1,000 copper ore", sized by the players of the last 7 days. 25, 50, 75 and 100 % are announced in chat, and everyone who helped gets the same reward, even if they are offline at the end. `/quest goal` shows how far it is.

Rewards of generated quests:

- A choice of up to three rewards of about the same value.
- A lucky bonus now and then, from a list in `config.yml`.
- A personal streak, which pays up to 50 % more for days in a row with a personal quest done.
- A reward multiplier.
- Money through an economy plugin, when you set `generator.rewards.money.command`, for example `eco give {player} {amount}`.

Your own quests can pay money too:

```json
{ "type": "justquests:money", "amount": 25 }
```

## Announcements

Everyone online hears about a new board, new weekly quests and a new server goal, and a click on the message opens the quest book. When the server goal is reached, harmless fireworks go up around every player. Each of these is a switch in the `announcements:` section.

## Quest givers

Look at a villager, any mob or an armor stand and type `/quest npc set [name]`. `&` colour codes work in the name. From then on, a right-click on it opens the quest book instead of trading. It stands still, stays silent, can't be hurt and never despawns. `/quest npc remove` makes it ordinary again.

For Citizens NPCs, give them the command `quest` with Citizens' own `/npc command add`, run as the player.

## PlaceholderAPI

With [PlaceholderAPI](https://placeholderapi.com/) on the server, scoreboards, tab lists and chat plugins can show:

| Placeholder | Shows |
|---|---|
| `%justquests_completed%` | Quests the player has completed, as on the leaderboard |
| `%justquests_active%` | Active quests |
| `%justquests_claimable%` | Rewards waiting |
| `%justquests_available%` | Quests to take now |
| `%justquests_rank%` | The player's place on the leaderboard |
| `%justquests_tracked%` | The quest in the boss bar |
| `%justquests_tracked_progress%` | Its progress, for example "12/32" |
| `%justquests_streak%` | Days in a row with a personal quest done |
| `%justquests_goal%` | The server goal |
| `%justquests_goal_progress%` | Its progress, for example "640/1000" |
| `%justquests_goal_percent%` | Its progress in percent, for example "64" |
| `%justquests_goal_left%` | Time left, for example "3d 4h" |
| `%justquests_goal_yours%` | The player's part |

## Files

In `plugins/JustQuests/`:

| File | What it is |
|---|---|
| `config.yml` | The settings, with the same names as the mod's `settings.json`, plus the quest book and boss bar options |
| `custom-quests.json` | Your own quests in the mod's format. Reloads by itself when saved. |
| `quests/` | More quest files, any names, sub-folders too. A file that is one quest gets its path as id (`quests/mining/iron.json` becomes `justquests:mining/iron`, the folder is the category); any other file holds many quests like `custom-quests.json`. See [Writing Quests](Writing-Quests#the-quests-folder). Since 0.7.2 their `"categories"` section (and a datapack's `categories.json`) gives the categories an item, a name and an order in the menu, see [Writing Quests](Writing-Quests#category-icons-names-and-order). |
| `players/<uuid>.json` | Each player's progress |
| `generator/` | The generator's state: board, personal and weekly quests, server goal |

## Moving a world from the mod to a plugin server

On its first start, the plugin takes over the progress (`<world>/justquests/progress.json`), the custom quests and the generator's board of the main world. A world played with the mod keeps its quests on the server.
