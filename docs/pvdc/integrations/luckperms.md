---
sidebar_position: 1
---

# LuckPerms

[LuckPerms](https://luckperms.net) lets you give groups and players different maximum view distances. PVDC works without it, but `pvdc.maxdistance` limits don't.

## Setting a limit

```
/lp group default permission set pvdc.maxdistance.8 true
/lp group vip permission set pvdc.maxdistance.16 true
/lp user Steve permission set pvdc.maxdistance.24 true
```

Players online are updated about a second and a half after you change something.

A limit isn't a view distance. A player with a limit of 16 who has chosen 10 still gets 10.

## When a player has more than one limit

- **The highest one is used**, including limits from every group they inherit. Group weight doesn't matter.
- **Limits for the player's current world come first.** They replace the normal limit, even if they are lower.
- Limits set to `false` are ignored.
- Players with `pvdc.bypass-maxdistance` have no limit.

:::tip[Giving someone a lower limit than their group]
Adding a lower `pvdc.maxdistance` to the player doesn't work, because the group's higher one is used. Set an admin override with `/pvdc set <chunks> <player>` instead.
:::

## Limits for each world

```
/lp group default permission set pvdc.maxdistance.6 true world=world_nether
```

Turn on `world-change-recalculate-view` in [`config.yml`](../config/config.yml.md) so that players are updated when they change world. See [Per-World View Distances](../usage/per-world.md).

## Offline players

`/pvdc get` and `/pvdc info` work out the limit for offline players too, but leave out limits for specific worlds and `pvdc.bypass-maxdistance`.

See [Permissions](../usage/permissions.md) for everything else you can set.
