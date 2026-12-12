# Troubleshooting

## First: run the self-test

`/quest test` checks the mod and writes a report to `justquests-diagnostics.log`. Add that file when you ask for help on [Discord](https://discord.gg/cMTGE9QCja) or in the [issue tracker](https://github.com/ErikEdits/JustQuests/issues).

## Quest check

*Since 0.7.2.* `/quest check` lists the problems the mod found in the quest files since they were last read: a file that is no JSON, a quest that could not be loaded, an unknown field, a `requires` naming no quest, an unknown item, a category of `categories.json` that no quest uses, and more. They are in the server log too. Operators get one line in the chat when they join and when a `/reload` or a saved quest file brings new problems, with a **[Show]** button. On the server plugin the problems are in the server log only.

## My quest doesn't show up

- **Run `/quest check`** (since 0.7.2): it names most of the reasons below.
- **Is the JSON valid?** A quest with an error is skipped, and the server log says why. Look for `Custom quest <id> failed` or `Quest <id> could not be loaded` (before 0.7.1: `Custom quest <id> invalid` or `Failed to parse quest`). A quest that `a part of it could not be read` is loaded without that part.
- **Does the key start with `_`?** In `custom-quests.json`, those are the examples and don't count as quests.
- **Is it in the right folder?** A datapack quest belongs in `data/<namespace>/justquests/quests/<id>.json`.
- **Did you reload?** Datapacks need `/reload`. `custom-quests.json` reloads by itself when saved.
- **Is the pack format right?** Minecraft warns about a datapack made for another version. Check `pack_format` in `pack.mcmeta`.
- **Does it have `permission`?** Players without the node don't see the quest.
- **Does it have `requires`?** It is locked until those quests are done. `/quest list` shows what it needs. Since 0.7.1 the log warns about a `requires` that names a quest that doesn't exist, with the quest that was probably meant.
- **Does it use an addon's objective?** The addon has to be on the server and the client.

## My goal doesn't count

| Situation | Reason and fix |
|---|---|
| `collect_item`, and the items came from crafting | `collect_item` only counts items picked up from the ground. Use `craft_item`, or `have_item` for any source. |
| `collect_item`, and the items came from a machine or a chest | Same reason. Use `have_item`. For Create's machines, see the [Create Addon](Create-Addon). |
| An item filter on `use_item` | `use_item` counts per item type and ignores filters. |
| A filter on `collect_item` with an anvil name | Filters are checked on the item the event is about. They work best with `consume_item`, `enchant_item` and `craft_item`. |
| Items were already in the inventory | Only `have_item` counts those. |
| `enchant_item`, and the item was enchanted at an anvil | By default `enchant_item` counts the enchanting table only. Add `"via": "anvil"` or `"via": "any"`, or use `anvil_item`. |
| The quest was not accepted | Goals only count for active quests. Check with `/quest progress`. |
| An item id that is a tag | `"minecraft:logs"` is no item: tags need `#`, as in `"#minecraft:logs"`. Since 0.7.1 the log says so. |
| A fluid as `item` | A fluid is no item. For fluids from Create's mixer, see [Create Addon](Create-Addon#fluids). |
| Two goals with the same `group` | The goals of a group are alternatives: one of them is enough. A group with only one goal (often a typo) makes that goal required like any other. |

## A Create goal doesn't count

- Does the machine have a known owner who is **offline**? Then nobody gets the progress.
- Was the machine placed before the addon was installed, or by a schematic? Then the nearest player within **32 blocks** gets it, so stay close, or place the machine again.
- Is the objective's `item` what comes **out** of the machine?
- A fluid needs `fluid`, not `item`, and only counts for `mix_item` and `compact_item` (addon 0.1.2).
- Does the machine work on an item? A saw cutting down a tree or a deployer working on a block doesn't count.

More in [Create Addon](Create-Addon).

## The quest book is empty

- Press **J** after joining the world. On 1.17 – 1.19.4 the book came with 0.7.0: with an older JustQuests there use `/quest list`.
- The mod has to be on the server **and** the client.
- Did you hide the built-in quests and turn off generated quests? Then only your own quests show. See [Settings](Settings).

## The rewards didn't arrive

Finished quests wait until you claim them. Click **Claim** in the book, use the chat button, or run `/quest claim`. To pay rewards out at once, set `"claimRewards": false` in [Settings](Settings).

## My resource pack doesn't change the book

- Is the pack turned on, and is it **above** other packs that change JustQuests?
- Is everything in `assets/justquests/`, with lowercase names and the folders from [Resource Packs](Resource-Packs)?
- Is a custom icon named after the **ID** (`icons/categories/technology.png`), not the shown name?
- Does a `settings.json` have a typo? The log then says `Could not read justquests:textures/gui/.../settings.json`.
- After changing files, press **F3 + T** to reload the packs.

## Which jar do I need?

The file name says it: `JustQuests-<loader>-<minecraft version>-<version>.jar`. Pick your exact Minecraft version. See [Installation](Installation).
