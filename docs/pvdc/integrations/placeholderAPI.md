---
sidebar_position: 2
---

# PlaceholderAPI

PVDC adds its own placeholders when [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is installed. You don't need to download an expansion.

| Placeholder | Shows |
| --- | --- |
| `%pvdc_chunks%` | The player's view distance in chunks |
| `%pvdc_chunks_<player>%` | Another player's view distance, such as `%pvdc_chunks_Steve%` |
| `%pvdc_afk%` | `AFK` or `Not AFK` |
| `%pvdc_afk_<player>%` | The same for another player |

- `chunks` shows the same number as [`/pvdc get`](../usage/commands.md#get). It doesn't include AFK limiting, performance modes or the player's video settings.
- `afk` follows [PVDC's AFK limiting](../usage/afk.md), not other AFK plugins. It always shows `Not AFK` for players who aren't limited.
- Placeholders are empty if the player is offline. Names must be typed in full.
