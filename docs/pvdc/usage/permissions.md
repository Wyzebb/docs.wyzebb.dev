---
sidebar_position: 2
---

# Permissions

You can use any permissions plugin, except that `pvdc.maxdistance.<chunks>` needs [LuckPerms](../integrations/luckperms.md).

## Commands

| Permission | Allows | Default |
| --- | --- | --- |
| `pvdc.set-self` | Setting your own view distance | Ops |
| `pvdc.set-others` | Overriding other players' view distances, and using `/pvdc menu` | Ops |
| `pvdc.get-self` | `/pvdc get` for yourself | Everyone |
| `pvdc.get-others` | `/pvdc get` for other players | Ops |
| `pvdc.reset-self` | `/pvdc reset` for yourself | Ops |
| `pvdc.reset-others` | `/pvdc reset` for other players, and the reset button in the menu | Ops |
| `pvdc.info-self` | `/pvdc info` for yourself | Ops |
| `pvdc.info-others` | `/pvdc info` for other players | Ops |
| `pvdc.ping-mode-set-self` | Changing your own ping mode | Ops |
| `pvdc.ping-mode-set-others` | Changing or viewing other players' ping mode | Ops |
| `pvdc.dynamic-mode-set` | Changing or viewing dynamic mode | Ops |
| `pvdc.db-view` | `/pvdc db` for any player | Ops |
| `pvdc.reload` | `/pvdc reload` | Ops |

`/pvdc help` and `/pvdc ping info` for yourself don't need a permission. Using `*` for everyone needs the same permission as using another player's name.

:::warning
`pvdc.reset-self` also removes an admin override, so a player with it can undo a view distance that you set for them.
:::

## Limits

| Permission | What it does |
| --- | --- |
| `pvdc.maxdistance.<chunks>` | The highest view distance a player can have, such as `pvdc.maxdistance.12`. Needs LuckPerms |

There is no limit by default other than `max-distance`. Admin overrides can go above it. See [LuckPerms](../integrations/luckperms.md) for how limits combine.

## Bypasses

| Permission | What it does | Default |
| --- | --- | --- |
| `pvdc.bypass-maxdistance` | Ignores `pvdc.maxdistance` limits | Nobody |
| `pvdc.bypass-afk` | Stops AFK limiting | Nobody |
| `pvdc.dynamic-mode-bypass` | Stops dynamic mode lowering your view distance | Nobody |

Ops don't have these by default, so that you can test each feature yourself.

:::tip[If a feature doesn't work on you]
Giving yourself `*` in LuckPerms includes the bypass permissions. Set the ones you don't want to `false`:

```
/lp user <you> permission set pvdc.bypass-afk false
```
:::
