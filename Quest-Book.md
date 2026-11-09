# Quest Book

The look of the book, the tracker and the popups can be changed with a resource pack, see [Resource Packs](Resource-Packs).

The quest book is part of the mod on Minecraft 1.20.1 and newer. On 1.18 and 1.19 you use the [commands](Commands) instead. On a plugin server the book is a chest menu, see [Server Plugin](Server-Plugin).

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

When a finished quest unlocks other quests, they are accepted for you at once, and a line in the chat says so. If you would rather choose, turn this off with the box on the book's start page or with `/quest autoaccept off`. New quests then come as a chat message with an Accept button. Team quests always wait for the button.

**Accept all** on the start page takes every quest you can take now, except team quests and generated quests.

## Finding your way around

- The list is grouped by category or by status. Click a group's header to fold it.
- From 15 quests on, a search field appears. It also finds quests in folded groups.
- The book has a stats page.
- A second click on the selected quest goes back to the start page.
- A locked quest lists the quests it still needs. Click one to jump to it: the book turns to its page, opens its group and clears the search if needed.

## Popups

When you complete a quest, a small notice appears in a corner of the screen. If the reward still waits, it tells you which key opens the book. Another notice shows when a new quest unlocks. Turn them off with the **Show popups** box on the book's start page.

## The quest tracker

The tracker shows your pinned quests and their goals in a corner of the screen, or your newest quests if none are pinned.

- Use the **pin button** in the book to pin an active quest.
- Use the **corner button** in the book's title bar to move the tracker.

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
| `pinned` | Your pinned quests |
| `folded` | Your folded groups |
