---
sidebar_position: 4
---

# AFK Limiting

Players who are AFK don't need many chunks. PVDC lowers their view distance until they come back, which saves the server from loading and ticking chunks for them. This is on by default.

## How it works

1. A player who does nothing for `afk-time` seconds becomes AFK.
2. Their view distance is lowered to `afk-chunks`. It is never raised.
3. As soon as they do something, it goes back to normal.

Moving, looking around, clicking and riding a moving vehicle all count as doing something. Chatting and using commands don't.

## Who isn't affected

- Players with `pvdc.bypass-afk`
- Spectators, unless you set `afk-spectators` to `false`

## Settings

```yaml title="plugins/PlayerViewDistanceController/config.yml"
# If chunks loaded will be limited for AFK players
afk-chunk-limiter: true

# Whether players should be set to the AFK limit on join until they first move
afk-on-join: false

# After how many seconds a player will be considered AFK
afk-time: 60

# The view distance of an AFK player (a player's view distance is never raised by going AFK)
afk-chunks: 2

# Whether spectators bypass AFK chunk limiting
afk-spectators: true

# Give AFK players a view distance of 0 instead of using afk-chunks
# Caution: setting to true may cause unexpected glitches
# Older server versions such as 1.20.6 don't support this, so afk-chunks is used on them instead
afk-void-world: false
```

`afk-chunks` can't take a player below `min-distance`.

### AFK farms

By default, [simulation distance](../faqs/sim_distance.md) goes down with view distance, so farms further away than `afk-chunks` stop working while a player is AFK. If you don't want that, raise `afk-chunks` or turn off `sync-simulation-distance`.

### `afk-on-join`

Players start AFK when they join and get their normal view distance once they move. This stops bots and idle players from loading many chunks. Join messages aren't sent while this is on.

### `afk-void-world`

AFK players aren't sent any chunks, so the world looks empty to them. The server still keeps 2 chunks loaded around each player, which is the lowest it supports. This can cause visual glitches, so test it first.

Older versions of Paper, such as 1.20.6, always send at least 2 chunks. On those, PVDC uses `afk-chunks` instead and says so in the console.

## Messages

Change `afk` and `afk-return` in [`messages.yml`](../config/lang.md), or set them to `"none"` to turn them off.
