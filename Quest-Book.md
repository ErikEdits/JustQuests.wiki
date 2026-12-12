# Quest Book

The look of the book, the tracker and the popups can be changed with a resource pack, see [Resource Packs](Resource-Packs).

The quest book is part of the mod on every version (on 1.17 – 1.19.4 since 0.7.0; before that they had only the [commands](Commands)). On a plugin server the book is a chest menu, see [Server Plugin](Server-Plugin).

| Key | What it does |
|---|---|
| **J** | Opens the quest book |
| **H** | Turns the quest tracker on or off |

You can change both keys in Minecraft's controls menu.

## Taking and finishing quests

1. Click a quest in the list to see its goals and rewards.
2. Click **Accept**. Your progress then shows in the book and in the tracker.
3. When the quest is done, its rewards wait for you. Click **Claim** in the book, use the button in the chat, or run `/quest claim`.

Some quests let you **pick one reward**. Click the option you want, then claim it.

**Abandon** drops a quest you have accepted.

## Quests that start by themselves

When a finished quest unlocks other quests, they are accepted for you at once, and a line in the chat says so. The first time you join a world, and when you turn this on, every quest you can take already is accepted as well (from 0.5.1), like **Accept all** would. Quests that the quest writer marked with `"auto_accept": false` always wait for you. If you would rather choose, turn this off with the box on the book's start page or with `/quest autoaccept off`. New quests then come as a chat message with an Accept button. Team quests always wait for the button.

**Accept all** on the start page takes every quest you can take now, except team quests and generated quests.

## Finding your way around

- The list is grouped by category or by status. Click a group's header to fold it.
- From 15 quests on, a search field appears. It also finds quests in folded groups.
- The book has a stats page.
- A second click on the selected quest goes back to the start page.
- A locked quest lists the quests it still needs. Click one to jump to it: the book turns to its page, opens its group and clears the search if needed.
- In singleplayer the book pauses the game, like the advancements screen (from 0.6.2). Turn it off with the **Pause the game in singleplayer** box on the book's start page. A world opened to LAN and a server never pause.

## Popups

When you complete a quest, a small notice appears in a corner of the screen. If the reward still waits, it tells you which key opens the book. Another notice shows when a new quest unlocks. Turn them off with the **Show popups** box on the book's start page.

**Put them where you like** (from 0.5.1): click the **popup button** in the book's title bar (next to the stats button), then click on the screen where the popups should appear. A sample popup follows the mouse, and the tracker is shown so you can keep clear of it. A right click goes back to the automatic place, Esc back to the book. The place is kept by the screen edges it is nearest to, so it stays right when the window or the GUI scale changes.

**With a minimap:** a minimap mod draws its map over whatever JustQuests shows in that corner. So with JourneyMap, FTB Chunks or VoxelMap (map at the top right) or Xaero's Minimap or Map Atlases (map at the top left), the popups and the tracker move down below the map when they share its corner. Popups you placed yourself stay where you put them. If you moved your map in the minimap mod's settings, move the tracker and the popups with their buttons.

## The quest tracker

The tracker shows your pinned quests and their goals in a corner of the screen, or your newest quests if none are pinned.

- Use the **pin button** in the book to pin an active quest.
- Use the **corner button** in the book's title bar to move the tracker.
- Under a minimap in the same corner, the tracker moves down below the map (from 0.5.1).

## Your own options

Your settings for the book and the tracker are in `config/justquests-client.json`. The book's buttons also change them.

| Key | Meaning |
|---|---|
| `hud` | Tracker on or off |
| `hudCorner` | `top_left`, `top_right`, `bottom_left` or `bottom_right` |
| `hudMax` | How many quests the tracker shows (1 – 5) |
| `byStatus` | Group the list by status instead of by category |
| `hideCompleted` | Hide finished quests |
| `popups` | Show the popups |
| `pauseGame` | The book pauses a singleplayer game (default: on) |
| `popupAnchor`, `popupX`, `popupY` | Where you put the popups: the screen edges (`top_right`, `bottom_center` …) and the distance from them. Empty: automatic |
| `pinned` | Your pinned quests |
| `folded` | Your folded groups |
