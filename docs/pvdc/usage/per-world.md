---
sidebar_position: 5
---

# Per-World View Distances

There are two ways to use different view distances in different worlds. You can use both.

| You want to | Use |
| --- | --- |
| Set a different **limit** in each world | LuckPerms and `world-change-recalculate-view` |
| Let players or admins **choose** one for each world | `world-independent` |

## Different limits in each world

1. Turn on recalculating in `config.yml`, then run `/pvdc reload`:

   ```yaml title="plugins/PlayerViewDistanceController/config.yml"
   world-change-recalculate-view: true
   ```

2. Give a group a limit in one world with LuckPerms:

   ```
   /lp group default permission set pvdc.maxdistance.6 true world=world_nether
   ```

In a world with its own limit, that limit **replaces** the player's normal one, even if it is lower.

Without `world-change-recalculate-view`, players keep the limit of the world they were in before until something else updates their view distance.

## Different choices in each world

```yaml title="plugins/PlayerViewDistanceController/config.yml"
world-independent: true
```

- `/pvdc <chunks>` and `/pvdc set` only change the world the player is in.
- Changing world always updates the view distance.
- A world with nothing saved uses what was saved while this was off, or the default.
- The [menu](./menu.md) asks which world to change.
- `/pvdc reset` resets every world.
- `/pvdc set` doesn't work for offline players, because PVDC can't tell which world you mean.

If you turn this off again, the values saved for each world stay in the database but aren't used.
