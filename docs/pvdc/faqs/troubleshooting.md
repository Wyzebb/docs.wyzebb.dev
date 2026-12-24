---
sidebar_position: 1
---

# Common Questions

Start with `/pvdc info <player>`. It shows the view distance in use and what is affecting it.

## Why is a player's view distance lower than I set?

One of these is probably lowering it. `/pvdc info` shows each one:

- They're AFK.
- Dynamic mode or ping mode is on.
- `use-client-view-distance` is on and their own render distance is lower.
- `max-distance` is lower.
- They have a `pvdc.maxdistance` limit. This doesn't affect admin overrides.

If **Applied View Distance** is right but they can't see that far, their own render distance is lower. PVDC can't change a player's video settings.

## Why does nothing happen when a player uses `/pvdc <chunks>`?

- **"You do not have permission"**: give them `pvdc.set-self`. Only ops have it by default.
- **They're told that an admin has set their view distance**: remove the override with `/pvdc reset <player>` or in the [menu](../usage/menu.md).

## Why don't AFK limits or dynamic mode affect me?

You probably have a bypass permission. Giving yourself `*` in a permissions plugin includes them. See [Bypasses](../usage/permissions.md#bypasses).

## I changed `default-distance`. Why do some players still have the old one?

The default only applies to players without a view distance of their own. Players who have used `/pvdc <chunks>` or been reset have one saved. To limit everyone, change `max-distance` or use [LuckPerms limits](../integrations/luckperms.md).

## Why didn't my config change do anything?

Run `/pvdc reload`. The [storage settings](../config/storage.md) need a restart. If it still doesn't work, check the console for errors, as a mistake in the file can stop it from loading.

## Why did PVDC turn itself off when the server started?

It couldn't open its database. The console shows why. Check the [storage settings](../config/storage.md), and that your MySQL server is running if you use it.

If the error mentions downloading libraries instead, check that the server can connect to the internet. Paper downloads the database drivers the first time.

## Can I turn off the messages?

Yes. Set a message to `"none"` in [`messages.yml`](../config/lang.md), or use the `msg-on-` settings in [`config.yml`](../config/config.yml.md).

## I still need help

Ask on [Discord](https://discord.gg/akbd8EPSgr) or open a [GitHub issue](https://github.com/Wyzebb/PlayerViewDistanceController/issues). Include your PVDC and server versions, the output of `/pvdc info <player>` and any errors from the console. Remove your database password if you share your config.
