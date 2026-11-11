# Settings

## Where they are

| File | Applies to |
|---|---|
| `<world>/justquests/settings.json` | One world. A `_help` text is inside. Change it, then run `/quest reload`. |
| `config/justquests.json` | Every world of the game or server. Created on the first start. |
| `config/justquests-client.json` | One player's quest book and tracker, see [Quest Book](Quest-Book) |
| `plugins/JustQuests/config.yml` | The plugin, with the same names, see [Server Plugin](Server-Plugin) |

A key in `config/justquests.json` wins over each world's own `settings.json`. Keys you leave out are decided per world. For example, a modpack can ship this to give its players only the pack's own quests:

```json
{ "generatedQuests": false, "mainQuests": false }
```

A command can't change a key that is set there. `/quest mainquests` and `/quest difficulty` say so.

## All keys

| Key | Default | Meaning |
|---|---|---|
| `mainQuests` | `true` | Show the 25 built-in quests. Quests from your own datapacks always show. |
| `announceCompletions` | `true` | Tell everyone when a player finishes a quest |
| `completionSound` | `true` | Sound on completion |
| `completionToast` | `true` | Action-bar message on completion |
| `claimRewards` | `true` | Finished quests wait until the player claims the rewards. `false` pays them out at once. |
| `autoAccept` | `true` | A quest is accepted by itself once the quests it requires are done, and on a player's first join every quest that is open from the start (not one with `"auto_accept": false`). Each player can change it with `/quest autoaccept`. |
| `discordWelcome` | `true` | One-time Discord invite on a player's first join |
| `generatedQuests` | `true` | Generated quests on or off |
| `generatedCount` | `5` | How many generated quests per board (1 – 20) |
| `difficulty` | `normal` | `easy`, `normal` or `hard` for generated quests |
| `generatorExclusiveClaims` | `true` | An accepted generated quest is locked for everyone else |
| `generatorOneActivePerPlayer` | `true` | At most one unfinished generated quest per player |
| `generatorReleaseOnAbandon` | `true` | An abandoned generated quest becomes available again |
| `generatorClaimExpiryHours` | `0` | Release accepted generated quests after this many hours (0 = never) |
| `generatorCycleHours` | `12` | Hours between new boards |
| `generatorCycleAnchorHour` | `0` | The hour of the first new board |
| `generatorModdedShare` | `0.35` | Share of generated quests that use content from supported mods |
| `generatorDisabledProfiles` | `[]` | Mod profiles to ignore, for example `["create"]` |
| `generatorAdaptiveBalancing` | `false` | Tune time estimates from how long quests really take |
| `generatorStats` | `true` | Anonymous statistics in `justquests/generator_v2_stats.json` |
