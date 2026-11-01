# Generated Quests

JustQuests makes a fresh board of quests every 12 hours, at 00:00 and 12:00 by default. Each quest is sized to a sensible amount of play time and paid with a fitting reward: gather, mine, craft, hunt, enchant, throw, brew and more. Nether and End quests appear once players have been there.

## Mods it knows

When these mods are installed, the board also offers quests for their content:

Farmer's Delight, Create, Mekanism, The Twilight Forest, Botania, Applied Energistics 2, Immersive Engineering, Biomes O' Plenty, Alex's Mobs, Tinkers' Construct and Ars Nouveau.

## First come, first served

On a server, a generated quest someone accepted is taken. The quest book shows *Taken by Steve* or *Reserved for you*.

By default a player holds one unfinished generated quest at a time, and an abandoned quest goes back on the board.

## Settings

Set these in [Settings](Settings):

| Key | Default | Meaning |
|---|---|---|
| `generatedQuests` | `true` | Generated quests on or off |
| `generatedCount` | `5` | How many quests per board (1 – 20) |
| `difficulty` | `normal` | `easy`, `normal` or `hard` |
| `generatorExclusiveClaims` | `true` | An accepted quest is locked for everyone else |
| `generatorOneActivePerPlayer` | `true` | At most one unfinished generated quest per player |
| `generatorReleaseOnAbandon` | `true` | An abandoned quest becomes available again |
| `generatorClaimExpiryHours` | `0` | Release accepted quests after this many hours (0 = never) |
| `generatorCycleHours` | `12` | Hours between new boards |
| `generatorCycleAnchorHour` | `0` | The hour of the first new board |
| `generatorModdedShare` | `0.35` | Share of quests that use content from supported mods |
| `generatorDisabledProfiles` | `[]` | Mod profiles to ignore, for example `["create"]` |
| `generatorAdaptiveBalancing` | `false` | Tune time estimates from how long quests really take |
| `generatorStats` | `true` | Anonymous statistics in `justquests/generator_v2_stats.json` |

## Commands for operators

| Command | What it does |
|---|---|
| `/quest difficulty [easy\|normal\|hard]` | Show or set the difficulty |
| `/quest reroll` | A new board now |
| `/quest generator status` | The generator's state |
| `/quest generator stats` | Its statistics |
| `/quest generator preview [n]` | A preview of the next board |
| `/quest generator explain <id>` | How a quest was put together |
| `/quest generator release <id>` | Free a quest someone has taken |

## On the plugin

The plugin's generator is built out for servers, with a board that grows with the player count, personal daily quests, weekly quests, a weekly server goal, and rewards with a choice of three. See [Server Plugin](Server-Plugin).
