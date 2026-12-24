---
sidebar_position: 2
---

# First Steps

With the default settings, everyone has a view distance of 32, AFK players are limited to 2 chunks, and only ops can change view distances. Here is how to set up the most common things.

After changing a file, run `/pvdc reload` to apply it. Only the [storage settings](../config/storage.md) need a restart.

## Choose the default view distance

Set these in `config.yml`:

```yaml title="plugins/PlayerViewDistanceController/config.yml"
default-distance: 12          # Java players who haven't chosen their own
bedrock-default-distance: 8   # The same for Bedrock players
max-distance: 20              # Nobody can go above this
min-distance: 4               # Nobody can go below this
```

:::note
A player never sees further than the render distance in their own video settings, whatever PVDC is set to.
:::

## Let players choose their own

Give players the `pvdc.set-self` permission. They can then use `/pvdc <chunks>`. With LuckPerms:

```
/lp group default permission set pvdc.set-self true
```

## Give ranks different limits

Set the maximum for each group with `pvdc.maxdistance.<chunks>`. This needs LuckPerms.

```
/lp group default permission set pvdc.maxdistance.10 true
/lp group vip permission set pvdc.maxdistance.16 true
```

If more than one limit applies to a player, the highest is used. See [LuckPerms](../integrations/luckperms.md) for details.

## Set one player's view distance yourself

Use `/pvdc set <chunks> <player>` or pick the player in `/pvdc menu`. This is an **admin override**: it stays until it is removed, even if it is above the player's limit.

## Help the server when it's busy

Turn on [dynamic mode](../modes/dynamic.md) with `/pvdc dynamic on`. Everyone's view distance goes down while the server is struggling and goes back up afterwards.

## Check that it works

`/pvdc info <player>` shows a player's current view distance and everything that affects it.
