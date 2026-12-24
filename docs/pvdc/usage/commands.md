---
sidebar_position: 1
---

# Commands

The main command is `/pvdc`. You can also use `/vd` or `/viewdistance`.

`<chunks>` means you must include a value, and `[player]` means it's optional. Use `*` as the player to mean **everyone online**.

| Command | What it does |
| --- | --- |
| [`/pvdc <chunks>`](#set) | Set your own view distance |
| [`/pvdc set <chunks> [player]`](#set) | Set your own view distance, or override someone else's |
| [`/pvdc get [player]`](#get) | Show a view distance |
| [`/pvdc reset [player]`](#reset) | Clear an override and set the view distance to the maximum |
| [`/pvdc info [player]`](#info) | Show everything that affects a view distance |
| [`/pvdc menu`](#menu) | Manage online players in a menu |
| [`/pvdc ping [on/off/info] [player]`](#ping) | Change ping mode for a player |
| [`/pvdc dynamic [on/off/info]`](#dynamic) | Change dynamic mode for the server |
| [`/pvdc db [player]`](#db) | Show a player's saved data |
| [`/pvdc reload`](#reload) | Reload the configuration files |
| `/pvdc help` | List the commands you can use |

Help and tab completion only show commands you have [permission](./permissions.md) to use. Everything except `menu` can be used from the console, as long as you name a player where one is needed.

### Offline players

`set`, `get`, `reset`, `info` and `db` work for players who are offline, as long as they have joined before. Tab completion only suggests online players unless `list-offline-players` is on in [`config.yml`](../config/config.yml.md), but you can always type the name.

## Changing view distances

### `/pvdc set <chunks> [player]` {#set}

**Without a player**, this sets your own view distance. `/pvdc <chunks>` does the same thing. You can't go above your [LuckPerms limit](../integrations/luckperms.md). If an admin has set your view distance, your choice is saved for when the override is removed.

**With another player's name**, this sets an admin override. It replaces the player's own choice and can be above their permission limit. It stays until you use `/pvdc reset <player>` or clear it in the [menu](./menu.md).

- `/pvdc set 12` sets your own view distance to 12.
- `/pvdc set 8 Steve` overrides Steve's view distance.
- `/pvdc set 10 *` overrides everyone who is online now. Players who join later aren't affected.

Values outside `min-distance` and `max-distance` are changed to the nearest one allowed. With [per-world view distances](./per-world.md), this changes the world the player is in and doesn't work for offline players.

### `/pvdc reset [player]` {#reset}

- Removes any admin override.
- Sets the player's own choice to the highest possible, in every world. Their LuckPerms limit and `max-distance` still apply.
- Turns off ping mode for them.

:::note
Reset gives a player the maximum, not `default-distance`. To go back to the default, clear **Player Preference** in the [menu](./menu.md).
:::

### `/pvdc menu` {#menu}

Opens a [menu](./menu.md) for managing online players.

## Looking up view distances

### `/pvdc get [player]` {#get}

Shows a player's view distance from their saved data and permissions. It leaves out AFK limiting, performance modes and the player's video settings, so it can be higher than the one in use.

### `/pvdc info [player]` {#info}

Shows everything PVDC knows. Use this first if a view distance isn't what you expect.

| Line | Meaning |
| --- | --- |
| Applied View Distance | The view distance in use now |
| Player Preference | What the player chose, if anything |
| Admin Override | What an admin set. Only shown if there is one |
| Client Setting | Render distance in the player's video settings |
| Permission Max | Highest view distance their permissions allow |
| Player State | `ACTIVE` or `AFK` |
| Player Type | Java or Bedrock |
| Ping Mode | On or off for this player, or disabled for the server |
| Dynamic Mode | On or off, and how many chunks it is taking away |
| Client Optimization | Whether `use-client-view-distance` is on |

Offline players only show what is saved.

### `/pvdc db [player]` {#db}

Shows the player's rows in the [database](../config/storage.md). `vd` is their own choice and `vd_admin` is the admin override. `0` means not set.

## Performance modes

### `/pvdc ping [on/off/info] [player]` {#ping}

Turns [ping mode](../modes/ping.md) on or off for a player, or shows whether it is on. `/pvdc ping` on its own switches yours. The player must be online, and ping mode must be enabled in `ping-mode.yml`.

### `/pvdc dynamic [on/off/info]` {#dynamic}

Turns [dynamic mode](../modes/dynamic.md) on or off for the whole server, or shows whether it is on. `/pvdc dynamic` on its own switches it. The choice is saved, so it stays the same after a restart.

## Configuration

### `/pvdc reload` {#reload}

Reloads `config.yml`, `messages.yml`, `ping-mode.yml` and `dynamic-mode.yml`, then updates everyone online. Changes to the [storage settings](../config/storage.md) need a restart.
