---
sidebar_position: 3
---

# Geyser and Floodgate

PVDC recognises Bedrock players who join through [Geyser](https://geysermc.org), so you can give them a different default view distance:

```yaml title="plugins/PlayerViewDistanceController/config.yml"
bedrock-default-distance: 12
```

This only changes the default. Limits, overrides and performance modes work the same for Bedrock and Java players.

## Setup

| Where Geyser runs | What you need |
| --- | --- |
| On the same server as PVDC | Nothing else |
| On a proxy, such as Velocity | Floodgate on the server that has PVDC, as well as on the proxy |

If you use a proxy, follow [Floodgate's setup guide](https://geysermc.org/wiki/floodgate/setup/) so that players keep their Floodgate UUIDs on your server.

To check that it works, run `/pvdc info <player>` for a Bedrock player. **Player Type** should say `Bedrock`.
