# Roadmap

What is being worked on right now and what comes after. Nothing here has a date yet. What is finished and released is in the [changelog](https://github.com/ErikEdits/JustQuests/blob/main/CHANGELOG.md).

## 0.6.0: the big update (in progress)

### Fixes and polish
- Popups that were still waiting when you left a world or server no longer show up in the next one.
- **NeoForge and Forge:** JustQuests no longer has to be installed on both sides. A player with it can join a server without it, and a player without it can join a server with it (and use `/quest` in the chat).
- Very big quest lists work on servers (they are packed before they are sent).
- A custom quest with a broken goal is skipped with a clear line in the log, instead of being finished the moment it is accepted.
- Resource packs: animated tiles and frames, more colours to change, tracker and popup fixes.
- The tracker never covers more than part of the screen. Quests that don't fit are counted in a "+N more quests" line.

### New goals (done)
All of them work in the mod and the plugin. How to write them: [Objectives](Objectives).

| Goal | What counts |
|---|---|
| `submit_item` | Handing items in from the quest book (they are taken from the inventory) |
| `fish_item` | Fishing up fish, treasure or junk |
| `trade_villager` | Trading with villagers |
| `brew_potion` | Brewing potions |
| `stat` | Play time, distance walked, flown or swum, jumps and other statistics |
| `interact_entity` | Riding, shearing, talking to or naming a mob |
| `use_block` | Ringing a bell, opening a chest, sleeping in a bed and more |
| `find_structure` | Finding a structure (village, monument, stronghold, also from mods) |
| `find_biome` | Entering a biome (an id or a tag) |

**More quest files (done):** `<world>/justquests/quests/` (on the plugin `plugins/JustQuests/quests/`) takes as many files as you like, with any names and in sub-folders. See [Writing Quests](Writing-Quests#the-quests-folder).

### Farmer's Delight built in (done)
No addon needed: it switches on by itself when [Farmer's Delight](https://modrinth.com/mod/farmers-delight) (or Farmer's Delight Refabricated on Fabric) is installed.
- `cut_item`: cutting on the cutting board, optionally with a certain tool.
- `cook_item`: cooking in the cooking pot, the skillet or on the stove, and servings taken from a feast.
- A goal for rich soil made from organic compost.
- Cooking pot meals and cutting board results also count for `craft_item`.
- Generated quests for cutting and cooking.

### Quests and progress
- **Daily and weekly quests:** a new set from a pool every day or week.
- **Secret quests** stay hidden until they are unlocked.
- **Conditions:** a quest can count only at night, in the rain, in a biome or dimension, or with an item in hand.
- **Chapter rewards** for finishing every quest of a category.
- **Badges** for milestones (done). If you want, you can link your Minecraft name to the [JustQuests Discord](https://discord.gg/cMTGE9QCja) and get your badges there as roles (opt-in, only when you link it yourself).

### Playing together
- **Community goals** that the whole server works on together.
- **Leaderboards** and a **team view** in the quest book.
- **Sharing quests** with other players, for quests whose writer allows it.

### Writing quests
- **Import** quest packs from FTB Quests and BetterQuesting (Heracles).
- **Quick-create** a quest from the item in your hand.
- **Pictures** in the quest text.

### Generated quests
- Quest chains with a little story.
- Quests that fit how far you are in the game (done).
- Quests to explore biomes and structures, deliveries, fishing, trading and brewing (done).

### Integrations and servers
- **JEI, REI and EMI:** items show which quest needs them, and the quest book links to the recipe.
- **Export and import** of player progress, for example when a server moves.
- **Seasonal events:** seasonal quests switch on by date, and the chat asks if you want to switch to the seasonal look.
- The [server plugin](Server-Plugin) catches up with the mod.

## After 0.6.0
- More mods built in, one or a few with each version.

Have an idea? Post it on the [issue tracker](https://github.com/ErikEdits/JustQuests/issues) or on [Discord](https://discord.gg/cMTGE9QCja).
