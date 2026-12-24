---
sidebar_position: 2
---

# Ping Mode

Ping mode lowers a player's view distance while their ping is high, so less chunk data is sent over a slow connection. It is turned on for each player separately.

## Turn it on

1. Set `enabled: true` in `ping-mode.yml` and run `/pvdc reload`. This makes ping mode available on your server, but doesn't turn it on for anyone.
2. Give players `pvdc.ping-mode-set-self` if you want them to be able to use it.
3. Players use `/pvdc ping on`. Admins can use `/pvdc ping on <player>`, `/pvdc ping on *` or the [menu](../usage/menu.md).

The choice is saved for each player.

## How it works

Every `interval`, PVDC checks the ping of each player with ping mode on and finds the largest reduction that applies. With the default settings:

| Ping | Chunks taken away |
| --- | --- |
| Below 150 ms | 0 |
| 150 to 299 ms | 2 |
| 300 to 399 ms | 3 |
| 400 ms or more | 5 |

Chunks are taken away from what the player would normally have. If [dynamic mode](./dynamic.md) is on too, both reductions apply.

## Settings

- `enabled` is whether ping mode can be used at all.
- `min` is the lowest view distance the mode will set.
- `max` is the highest view distance a player can have while the mode is on for them.
- `interval` is how often to check, in ticks. 20 ticks is 1 second.
- `pings` lists the reductions as `ping: chunks`. Use whole numbers, and add as many as you like.

```yaml title="plugins/PlayerViewDistanceController/ping-mode.yml"
# Whether the ping command can be used at all. Use permissions to set who can use it! (dynamic mode enabled key does not work in the same way)
enabled: false

# Min and max values ping mode will set a player's view distance to (must be within the boundaries in config.yml)
min: 2
max: 32

interval: 600  # (ticks)

# Ping is checked every interval for players with the mode active and view distance is optimised as follows:
# Players have their view distance reduced by the chunks specified (never below min or above max)

# Format:
# {PING}: {CHUNKS}

pings:
  150: 2
  300: 3
  400: 5
```

Players are told when their view distance goes down. Set `ping-optimised` to `"none"` in [`messages.yml`](../config/lang.md) to stop this.
