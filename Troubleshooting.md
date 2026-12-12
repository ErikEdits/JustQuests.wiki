# Troubleshooting

## First: run the self-test

`/quest test` checks the mod and writes a report to `justquests-diagnostics.log`. Add that file when you ask for help on [Discord](https://discord.gg/cMTGE9QCja) or in the [issue tracker](https://github.com/ErikEdits/JustQuests/issues).

## My quest doesn't show up

- **Is the JSON valid?** A quest with an error is skipped, and the server log says why. Look for `Custom quest <id> failed`, `Custom quest <id> invalid` or `Failed to parse quest`.
- **Does the key start with `_`?** In `custom-quests.json`, those are the examples and don't count as quests.
- **Is it in the right folder?** A datapack quest belongs in `data/<namespace>/justquests/quests/<id>.json`.
- **Did you reload?** Datapacks need `/reload`. `custom-quests.json` reloads by itself when saved.
- **Is the pack format right?** Minecraft warns about a datapack made for another version. Check `pack_format` in `pack.mcmeta`.
- **Does it have `permission`?** Players without the node don't see the quest.
- **Does it have `requires`?** It is locked until those quests are done. `/quest list` shows what it needs.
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

## A Create goal doesn't count

- Does the machine have a known owner who is **offline**? Then nobody gets the progress.
- Was the machine placed before the addon was installed, or by a schematic? Then the nearest player within **32 blocks** gets it, so stay close, or place the machine again.
- Is the objective's `item` what comes **out** of the machine?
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
