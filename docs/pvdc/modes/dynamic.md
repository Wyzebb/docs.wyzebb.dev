---
sidebar_position: 1
---

# Dynamic Mode

Dynamic mode lowers everyone's view distance while the server is struggling, and raises it again when things calm down.

It uses **MSPT**, the average time the server takes to run one tick. A server needs to stay below 50 MSPT to run at the full 20 ticks per second.

## Turn it on

Run `/pvdc dynamic on`, or set `enabled: true` in `dynamic-mode.yml` and run `/pvdc reload`. Both are remembered after a restart. It needs `pvdc.dynamic-mode-set`.

## How it works

Every `interval`, PVDC checks the MSPT and finds the largest reduction that applies. With the default settings:

| MSPT | Chunks taken away |
| --- | --- |
| Below 45 | 0 |
| 45 to 50 | 1 |
| 50 to 55 | 2 |
| 55 or more | 4 |

Chunks are taken away from what each player would normally have, so players with higher limits still see further than others. It never raises a view distance.

Players with `pvdc.dynamic-mode-bypass` aren't affected.

## Settings

- `min` is the lowest view distance the mode will set.
- `max` is the highest view distance a player can have while the mode is on for them.
- `interval` is how often to check, in ticks. 20 ticks is 1 second.
- `mspt` lists the reductions as `MSPT: chunks`. Use whole numbers, and add as many as you like.

```yaml title="plugins/PlayerViewDistanceController/dynamic-mode.yml"
# Whether dynamic mode is activated on the server (ping mode enabled key does not work in the same way)
enabled: false

# Min and max values dynamic mode will set a player's view distance to (must be within the boundaries in config.yml)
min: 2
max: 32

interval: 1200  # (ticks)

# MSPT is checked every interval and view distance is optimised as follows:
# All players have their view distance reduced by the chunks specified (never below min or above max)
# Permission node 'pvdc.dynamic-mode-bypass' bypasses this.

# Format:
# {MSPT}: {CHUNKS}

mspt:
  45: 1
  50: 2
  55: 4
```

To tell players when their view distance goes down, turn on `msg-on-dynamic-mode` in [`config.yml`](../config/config.yml.md).

:::note[Folia]
Folia runs each region of the world separately, so PVDC uses the MSPT of the region each player is in. Only players in a struggling region have their view distance lowered.
:::
