# Generated Quests

JustQuests makes a fresh board of quests every 12 hours, at 00:00 and 12:00 by default. Each quest is sized to a sensible amount of play time and paid with a fitting reward: gather, mine, craft, hunt, enchant, throw, brew and more. Nether and End quests appear once players have been there.

Since 0.6.5 the board also asks for statistics (jump, walk, swim, go by boat, glide with elytra - distances in blocks -, sleep, play note blocks, ring bells), right-clicking mobs (shear sheep, milk cows, brush armadillos, talk to villagers), using blocks (composter, honey bottles) and the anvil (repair, rename), and for newer content where the game has it (trial chambers, the crafter, bundles, the pale garden, happy ghasts).

## Quest chains

Now and then (0.6.5) the board holds a chain of 2 or 3 quests of one theme, such as *Lumber Saga I*, *II* and *III*:

- Each part is unlocked by the one before. The parts get longer, and the last one pays half as much again.
- The steps go forward where they can: gather, then smelt, then craft, then use. They never go back (red sandstone comes before smooth red sandstone), and the next step of the same thing, such as iron ore and then iron ingots, is picked more often.
- The chain takes one place on the board; its later parts are locked follow-ups on top.
- The next part is never taken by auto-accept: the chat says it is unlocked, with an Accept button.
- With first come, first served the next part belongs to the player who finished the part before it.
- A chain somebody started stays through up to 3 new boards and through `/quest reroll`. A chain nobody touched leaves with its board, and so does a finished one.

`generatorQuestChains: false` turns them off.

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
| `generatorQuestChains` | `true` | Quest chains on the board (see above) |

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
