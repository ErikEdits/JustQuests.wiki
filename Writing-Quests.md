# Writing Quests

You can put quests in three places. All use the same format.

| Where | Good for | How it updates |
|---|---|---|
| `<world>/justquests/custom-quests.json` | Quests for one world or server | Reloads by itself when you save the file |
| `<world>/justquests/quests/` (0.6.0): any number of files, any names, sub-folders too | Big quest lines split into many files | Reloads by itself when you save a file |
| A datapack: `data/<namespace>/justquests/quests/<id>.json` | Modpacks and sharing | Run `/reload` |

On the plugin, the file is `plugins/JustQuests/custom-quests.json`, and the folder is `plugins/JustQuests/quests/`. See [Server Plugin](Server-Plugin).

`custom-quests.json` is created on the first start, with explained examples inside. Their keys start with `_`, so they don't show up as quests. To use one, copy it and remove the `_`.

A custom quest replaces a datapack quest with the same id.

## A first quest

```json
{
  "title": { "en_us": "Sharp Start", "de_de": "Scharfer Start" },
  "description": "Mine some iron, then enchant a sword.",
  "category": "combat",
  "objectives": [
    { "type": "justquests:mine_block", "block": "minecraft:iron_ore", "count": 8 },
    { "type": "justquests:enchant_item", "item": "#minecraft:swords", "count": 1 }
  ],
  "rewards": [
    { "type": "justquests:give_item", "item": "minecraft:diamond", "count": 2 },
    { "type": "justquests:title", "title": "Well done!", "subtitle": "Sharp Start complete" }
  ]
}
```

In a datapack this is one file. In `custom-quests.json` it goes under a key, which becomes the quest's id:

```json
{
  "sharp_start": {
    "title": "Sharp Start",
    "objectives": [
      { "type": "justquests:mine_block", "block": "minecraft:iron_ore", "count": 8 }
    ],
    "rewards": []
  }
}
```

A key without a namespace gets `justquests:`, so this quest is `justquests:sharp_start`.

## Quest fields

| Field | Default | Meaning |
|---|---|---|
| `title` | required | The name, as text or a per-language map |
| `objectives` | required | The goals, see [Objectives](Objectives) |
| `rewards` | required | The rewards, see [Rewards](Rewards). Can be an empty list. |
| `description` | empty | Text in the quest book, as text or a per-language map |
| `category` | `datapack` | The group in the quest book. See folders below. |
| `sort` | `0` | The order within the category: lower numbers come first |
| `mode` | `all` | `all`: every goal is needed. `any`: one goal finishes the quest. |
| `requires` | none | Quests that must be done first |
| `requires_min` | all of them | Only this many of `requires` must be done, for example any 12 of 16 |
| `repeatable` | `false` | The quest can be done again |
| `cooldown_hours` | none | How long a repeatable quest waits before it can be taken again |
| `icon` | from the first goal | An item for the quest book: an id, or one with properties, see [Icons](#icons) |
| `permission` | none | Only players with this node see and take the quest, see [Permissions](Permissions) |
| `team` | `false` | A quest for a whole team, see [Team Quests](Team-Quests) |
| `reset_on_death` | `false` | The progress goes back to zero when the player dies |
| `auto_accept` | `true` | `false`: the quest is never accepted by itself (auto-accept); the player takes it with its Accept button |
| `count_earlier` | `false` | `true`: what the player did before accepting counts at once (from 0.6.2), see [Counting what came before](#counting-what-came-before) |

## Counting what came before

Goals count from the moment a quest is accepted. With `"count_earlier": true` a quest also counts what the player did before, so "eat 10 different foods" is done at once for a player who ate them already.

```json
{
  "title": "Gourmet",
  "count_earlier": true,
  "objectives": [
    { "type": "justquests:consume_item", "item": "#c:foods", "count": 10, "distinct": true }
  ],
  "rewards": []
}
```

- It works for the eat and drink goals (`consume_item`), with or without `item`. JustQuests reads Minecraft's "Times Used" statistic: a `distinct` goal counts every food eaten before, a normal one how many were eaten.
- Since 0.7.1 an addon's own goals can take part too, if the addon tells JustQuests what was done before (see [Writing an Addon](Writing-an-Addon#count_earlier-for-your-goal)).
- A goal with a potion, enchantment or name filter starts at zero, because the statistic can't tell those apart. Team quests start at zero too.
- For food you can also plant (carrots, potatoes, berries), Minecraft counts planting as "used" as well.
- The quest book shows these numbers already while the quest is locked or not accepted yet, and they follow along while the player eats *(since 0.6.3)*.
- With `"reset_on_death": true` as well, only what came after the player's last death counts, also while the quest is locked or not accepted yet *(since 0.7.3)*. Without it, a death changes nothing for what came before.
- Only the first time counts what came before: when a repeatable quest is taken again, it starts at zero *(since 0.6.3)*.

## Icons

`icon` is usually an item id. Some items only get their look from a property: a potion from its
effect, or Automobility's front attachments and automobiles from their parts. For those, `icon`
can carry the properties the way `/give` writes them *(since 0.5.3)*:

```json
"icon": "minecraft:potion[minecraft:potion_contents={potion:'minecraft:swiftness'}]"
```

- Before Minecraft 1.20.5 the properties are NBT, as in `/give` there: `"minecraft:potion{Potion:'minecraft:swiftness'}"`.
- To find an item's properties, hold it and run `/data get entity @s SelectedItem`.
- An item that the creative inventory only lists as variants, never plain, is shown as its first variant, even without properties.
- The server plugin shows the plain item in its chest menus.

## Languages

`title`, `description`, `label` and `message` can be plain text or a map per language:

```json
"title": { "en_us": "Sharp Start", "de_de": "Scharfer Start", "fr_fr": "Bon départ" }
```

Players see their own language, with English as the fallback. Item, block and mob names are translated by the game.

## Folders are categories

A quest in `data/<namespace>/justquests/quests/mining/iron.json` has the id `<namespace>:mining/iron`. If it names no `category`, the first folder is its category, so this one is in `mining` and the book shows "Mining". Deeper folders only sort the files.

The same works for keys like `"mining/iron"` in `custom-quests.json`, and for sub-folders of the plugin's `quests/` folder.

A resource pack can translate a category with the key `justquests.category.mining`.

## Category icons, names and order

*Since 0.7.2, in the mod and the plugin.*

A pack can give its categories an item as icon, a name and a place in the book, without a resource pack. In a datapack this is the file `data/<namespace>/justquests/categories.json`; in `custom-quests.json` and the files of the quests folder it is a `"categories"` section next to the quests:

```json
{
  "technology": {
    "icon": "minecraft:redstone",
    "name": { "en_us": "Technology", "de_de": "Technik" },
    "sort": 1
  },
  "mining": { "icon": "minecraft:iron_pickaxe", "sort": 2 }
}
```

| Field | What it does |
|---|---|
| `icon` | An item, shown for the category in the book's headers and on the statistics page. A resource pack's picture `icons/categories/<id>.png` still comes first. On the plugin it is the item in the menu. |
| `name` | The shown name: one text, or one per language like a quest's `title` (the player's language, else `en_us`). Without it the book uses the translation key `justquests.category.<id>`, then the id ("mob_drops" is "Mob drops"). |
| `sort` | Lower numbers come first in the book, the plugin's menu and the chat lists. Categories without `sort` count as 0 and go by their id. |

Every field is optional. When several files describe the same category, the custom files win over the datapacks, field by field. `/quest check` names a category that no quest uses (with the one probably meant), an `icon` that is no item and a `sort` that is no number.

## The quests folder

*Since 0.6.0, in the mod and the plugin.*

Next to `custom-quests.json`, the folder `<world>/justquests/quests/` (on the plugin `plugins/JustQuests/quests/`) takes as many `.json` files as you like. They can have any names and sit in sub-folders, so a big quest line doesn't have to live in one file.

- A file with `objectives` at the top is **one quest**. Its path is its id: `quests/mining/iron.json` is `justquests:mining/iron`, with "mining" as its category.
- Any other file holds **many quests**, keyed by id, exactly like `custom-quests.json`.
- Every file reloads by itself when it changes.
- When the same id is in two files, the server log says which one wins.

## New fields after an update

*Since 0.6.4, in the mod and the plugin.*

The first time a world (or the plugin) starts with a new JustQuests version, every quest in your quest files gets the fields it doesn't have yet, each as `null`:

```json
  "auto_accept": null,
  "count_earlier": null
```

`null` means "not set": the quest works exactly as before until you put a value there. So after an update you see every new field in your own files and don't have to look them up.

- **Which files:** every `.json` in the quests folders, sub-folders too: `<world>/justquests/quests/` (plugin: `plugins/JustQuests/quests/`) and `data/<namespace>/justquests/quests/` of each datapack folder in the world's `datapacks/`. Files in jars and zips and the quests of the generator are never touched.
- **Only new lines:** the rest of the file keeps its order, spacing, line endings and comments. A file that can't be read safely, or one over 16 MB, is left alone; the server log names it.
- **Backup first:** everything in the quests folder is copied to `backup/<version>_<time>/` inside it. Then each changed file is read again and must read like before, and every quest in it must still load - otherwise the file is put back. A clean backup is deleted after 3 days. These backup folders are never read as quests.
- **Any time:** `/quest fields` (operators) does the same, for example after you added new files.
- **Settings:** the section `questFileFields` in `config/justquests.json` (plugin: `config.yml`), see [Settings](Settings#new-fields-in-quest-files).

## Chains

`requires` locks a quest until other quests are done:

```json
{
  "title": "Iron Age",
  "requires": ["justquests:stone_age", "justquests:copper_age"],
  "objectives": [
    { "type": "justquests:smelt_item", "item": "minecraft:iron_ingot", "count": 16 }
  ],
  "rewards": [ { "type": "justquests:xp", "amount": 100 } ]
}
```

With `"requires_min": 1`, one of the two is enough. The book then says "Needs 1 of 2 quests".

Once a quest unlocks, it starts by itself for the player, unless they turned that off with `/quest autoaccept off`. On a player's first join, every quest that is open from the start is accepted the same way. Server owners set the default with `autoAccept` in [Settings](Settings). A quest with `"auto_accept": false` never starts by itself: the chat offers its Accept button instead, which suits a quest the player should choose on purpose, like a hard challenge.

## Repeatable quests

```json
{
  "title": "Daily Wheat",
  "repeatable": true,
  "cooldown_hours": 24,
  "objectives": [
    { "type": "justquests:collect_item", "item": "minecraft:wheat", "count": 32 }
  ],
  "rewards": [ { "type": "justquests:xp", "amount": 50 } ]
}
```

## Example datapack

The [example datapack](https://github.com/ErikEdits/JustQuests/tree/main/docs/example-datapack) has one quest for every objective and reward type, plus tags, filters, chains, repeatable and multi-language quests. Copy it into your world's `datapacks` folder, run `/reload`, then `/quest list examples`.
