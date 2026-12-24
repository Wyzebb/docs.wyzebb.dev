---
sidebar_position: 3
---

# Menu

`/pvdc menu` lets you manage players who are online without typing commands. You need `pvdc.set-others` to open it.

## Choosing a player

The first page lists everyone online in alphabetical order. Click a head to see that player's settings.

| Button | What it does | Extra permission |
| --- | --- | --- |
| Player Preference | Changes the view distance the player chose for themselves | |
| Admin Override | Changes the view distance that replaces their own choice | |
| Ping Mode | Turns ping mode on or off for them. Only shown if ping mode is enabled | `pvdc.ping-mode-set-others` |
| Reset Saved Data | Does the same as `/pvdc reset`, after asking you to confirm | `pvdc.reset-others` |

## Changing a view distance

Use the red and green wool to go down or up by 1, 3 or 5 chunks, then click **Confirm**. Nothing is saved until you do.

**Clear** removes the saved value. It only appears if there is one:

- Clearing **Admin Override** goes back to the player's own choice.
- Clearing **Player Preference** goes back to the default view distance.

If [per-world view distances](./per-world.md) are on, you choose a world first.

## Changing the text

Menu text is in [`messages.yml`](../config/lang.md), under `# Menus`.
