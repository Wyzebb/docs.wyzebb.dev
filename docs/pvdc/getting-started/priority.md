---
sidebar_position: 3
---

# How View Distance Is Decided

Several things can affect a player's view distance. PVDC works through them in this order:

```mermaid
graph TD;
    A{"Is there an admin override?"} -- Yes --> B["Use the override"]
    A -- No --> C["Use the player's own choice, or the default"]
    C --> D["Lower it to their LuckPerms limit"]
    B --> E["Lower it to the client's setting, if turned on"]
    D --> E
    E --> F["Take away chunks for dynamic mode"]
    F --> G["Take away chunks for ping mode"]
    G --> H["Keep it between min-distance and max-distance"]
    H --> I["Lower it to afk-chunks if the player is AFK"]
```

## The starting point

- An **admin override** is set with `/pvdc set <chunks> <player>` or in the [menu](../usage/menu.md). It beats the player's own choice and their permission limit, and stays until it is removed.
- The **player's own choice** is set with `/pvdc <chunks>`. It can't be above their [LuckPerms limit](../integrations/luckperms.md).
- The **default** is `default-distance`, or `bedrock-default-distance` for Bedrock players. It is only used if the player has never chosen one, and the LuckPerms limit still applies.

## What can lower it

These never raise a view distance:

- The player's own video settings, if [`use-client-view-distance`](../config/config.yml.md) is on
- [Dynamic mode](../modes/dynamic.md)
- [Ping mode](../modes/ping.md)
- [Being AFK](../usage/afk.md)

They are temporary. The view distance goes back up when they no longer apply.

## Example

A player chose 20 chunks. Their group has `pvdc.maxdistance.16`, dynamic mode is taking away 2 chunks and ping mode is taking away 3.

1. Their choice of 20 is lowered to their limit of **16**.
2. Dynamic mode takes away 2, leaving **14**.
3. Ping mode takes away 3, leaving **11**.
4. If they go AFK, they get `afk-chunks`, which is **2** by default.

If an admin had set them to 24, steps 2 to 4 would start from 24 instead of 16.

## When it is updated

PVDC works out a player's view distance again when:

- they join, or go AFK or come back
- their saved data or ping mode is changed by a command or the menu
- their LuckPerms permissions or groups change
- dynamic mode or ping mode does its regular check
- they change world, if [`world-change-recalculate-view`](../config/config.yml.md) or `world-independent` is on
- they change their video settings, if `use-client-view-distance` is on
- `/pvdc reload` is used
