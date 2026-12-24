---
sidebar_position: 2
---

# Messages

Every message, menu title and command description is in `messages.yml`. Run `/pvdc reload` after changing it.

- Set a chat message to `"none"` to turn it off.
- Words in curly brackets, such as `{chunks}`, are replaced when the message is sent. You can move or remove them.
- Use `§` codes to add colours.
- The prefix and main colours are set in [`config.yml`](./config.yml.md#colours-and-prefix).
- The headings and labels in `/pvdc help`, `/pvdc info` and `/pvdc db`, and the update message for ops, can't be changed.

:::tip[When messages are sent]
Settings that start with `msg-on-` in [`config.yml`](./config.yml.md) choose when players are told about their view distance.
:::

## Placeholders

| Placeholder | Meaning |
| --- | --- |
| `{chunks}` | The view distance the message is about |
| `{maxChunks}` | The highest view distance the player is allowed. Only in `not-max` |
| `{override}` | The view distance an admin set. Only in `self-view-distance-overridden` |
| `{target-player}` | The name of the player the message is about |
| `{mode}` | The text of `mode-on` or `mode-off` |

Each one only works in the messages that use it by default. [PlaceholderAPI](../integrations/placeholderAPI.md) placeholders don't work in this file.

## Other languages

PVDC comes with English messages. To use another language, translate the text in `messages.yml`. Your changes are kept when you update, and new messages are added in English.

If you used a language file in 2.x.x, [it is copied for you](../migrating/from-2.md).

## Default file

```yaml title="plugins/PlayerViewDistanceController/messages.yml"
# To prevent a specific message from being sent, set it to "none"

# View distance changes
join: "Your maximum view distance is currently set to {chunks} chunks"
not-max: "Your view distance is set to {chunks}. Use /pvdc <chunks> to alter this to a max of {maxChunks} for this world! Use /pvdc reset to max your view distance globally."

self-view-distance-change: "You changed your maximum view distance to {chunks} chunks"
self-view-distance-overridden: "Your view distance of {chunks} chunks was saved, but an admin has set your view distance to {override} chunks"
sender-view-distance-change: "{target-player}'s maximum view distance was changed to {chunks} chunks"
target-view-distance-change: "Your maximum view distance has been changed to {chunks} chunks"
all-online-change: "The maximum view distance of all online players has been set to {chunks} chunks"

view-distance-get: "{target-player}'s maximum view distance is currently set to {chunks} chunks"
self-view-distance-get: "Your maximum view distance is currently set to {chunks} chunks"

reset: "You reset {target-player}'s saved view distance!"
self-reset: "You reset your saved view distance!"


# AFK
afk: "You're AFK, so your view distance has been restricted to {chunks} chunks!"
afk-return: "Your view distance has returned to normal!"


# Performance Modes
mode-on: "on"
mode-off: "off"

ping-mode-change-self: "You turned {mode} ping mode!"
ping-mode-change-others: "{target-player}'s ping mode is now {mode}!"
ping-mode-change: "Your ping mode is now {mode}!"
ping-optimised: "Your view distance has been optimised for ping!"
ping-info: "Ping mode is turned {mode} for you!"
ping-info-others: "Ping mode is turned {mode} for {target-player}!"
ping-mode-disabled: "Ping mode is disabled on this server!"

dynamic-mode-change: "Dynamic mode is now {mode}!"
dynamic-info: "Dynamic mode is turned {mode}!"
dynamic-mode-reduced: "Your view distance has been reduced by dynamic mode!"

db-header: "Database view for player {target-player}:"
db-empty: "There is no saved data for {target-player}"

reload: "PVDC configuration reloaded!"


# Errors / Warnings
not-player: "You must be a player to do this!"
not-offline-cmd: "This command does not currently support offline players!"
player-not-found: "The player {target-player} could not be found!"
chunks-too-high: "You are only permitted to set your view distance to a maximum of {chunks} chunks!"

no-keys-ping: "There are missing config keys for ping mode. Please contact the server admin!"
no-keys-dynamic: "There are missing config keys for dynamic mode. Please contact the server admin!"

reload-failed: "PVDC could not be reloaded. Check the console for details!"
no-permission: "You do not have permission to execute this command!"
incorrect-args: "Incorrect arguments - Use /pvdc help for help"


# Menus
menu-title-players: "Select a Player"
menu-title-actions: "Settings for {target-player}"
menu-title-worlds: "Select a World"
menu-title-number: "Select View Distance"
menu-title-confirm: "Confirm Action"

menu-back: "§eBack"
menu-close: "§cClose"
menu-previous-page: "§ePrevious Page"
menu-next-page: "§eNext Page"
menu-confirm: "§aConfirm"
menu-cancel: "§cCancel"
menu-click-to-modify: "§7Click to modify"

menu-preference: "§aPlayer Preference"
menu-admin-override: "§cAdmin Override"
menu-ping-mode: "§bPing Mode: {mode}"
menu-reset: "§eReset Saved Data"
menu-clear: "§eClear"
menu-value: "§f{chunks} chunks"
menu-not-set: "§7Not set"


# Commands
get-cmd-description: "Displays a player's max view distance, excluding AFK and performance mode effects"
help-cmd-description: "Displays the plugin's help message"
reset-cmd-description: "Resets a player's max view distance"
set-cmd-description: "Set your own max view distance or the max view distance of another player"
ping-cmd-description: "Toggles ping mode"
dynamic-cmd-description: "Toggles dynamic mode"
info-cmd-description: "Displays a player's view distance information"
db-cmd-description: "Displays a player's database information"
menu-cmd-description: "Opens a menu to manage players' view distances"
reload-cmd-description: "Reloads the plugin's configuration files"
```
