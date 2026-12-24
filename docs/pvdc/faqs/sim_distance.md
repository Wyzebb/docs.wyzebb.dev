---
sidebar_position: 2
---

# Simulation Distance

**View distance** is how far away a player can see. **Simulation distance** is how far away things happen: mobs move, crops grow, fluids flow and redstone works. Chunks outside it can be seen, but are frozen. The [Minecraft Wiki](https://minecraft.wiki/w/Simulation_distance) explains it in more detail.

Ticking chunks is a lot of work for the server, so lowering simulation distance often helps performance more than lowering view distance.

## What PVDC does

`sync-simulation-distance` in [`config.yml`](../config/config.yml.md) decides what happens:

| Setting | Simulation distance |
| --- | --- |
| `true` (default) | Always the same as the view distance PVDC sets |
| `false` | Not changed by PVDC, so your server's own setting is used |

:::warning
With this on, a player with a view distance of 32 also has a simulation distance of 32. If players have high view distances, consider turning it off and setting a lower `simulation-distance` in `server.properties`.
:::

## If farms stop working

With syncing on, anything that lowers a player's view distance also stops distant farms, including [AFK limiting](../usage/afk.md) and [performance modes](../modes/dynamic.md). Either turn off `sync-simulation-distance` or raise `afk-chunks`.

Restart the server or have players rejoin after turning it off, so that they stop using the simulation distance they already had.
