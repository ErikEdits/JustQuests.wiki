# Permissions

With LuckPerms or another permission mod, every command has a node.

| Node | Default without a permission mod |
|---|---|
| `justquests.command.<name>`: `list`, `categories`, `stats`, `leaderboard`, `progress`, `accept`, `abandon`, `claim`, `submit`, `team`, `discord` | everyone |
| `justquests.admin.<name>`: `reload`, `check`, `reroll`, `mainquests`, `difficulty`, `generator`, `test`, `admin`, `discord` (`/quest discord setup`) | operators (level 2) |
| The `permission` of a quest, for example `myserver.vip` | operators (level 2) |

`justquests.admin.*` gives all operator commands.

## Quests for some players only

Give a quest a `permission`:

```json
{
  "title": "VIP Quest",
  "permission": "myserver.vip",
  "objectives": [
    { "type": "justquests:reach_level", "level": 10 }
  ],
  "rewards": []
}
```

Players without the node don't see it in `/quest list`, in the quest book or in tab completion.

NeoForge and Forge learn the quest nodes when the server starts, so a node added while the server runs works after the next restart. Fabric needs no restart.

The Fabric builds bundle [fabric-permissions-api](https://github.com/lucko/fabric-permissions-api).

## On the plugin

The plugin adds `open`, `track`, `bossbar`, `book` and `goal` to the player nodes. Its operator commands are `reload`, `reroll`, `mainquests`, `difficulty`, `generator`, `npc`, `test` and `admin`.
