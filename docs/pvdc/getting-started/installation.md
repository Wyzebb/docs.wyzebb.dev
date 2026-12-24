---
sidebar_position: 1
---

# Installation

## Requirements

- Paper 1.20 or newer, or a fork of it such as Purpur or Folia. **Spigot and CraftBukkit don't work.**
- Java 17 or newer.
- An internet connection the first time the server starts with PVDC, so that Paper can download the database drivers.

LuckPerms, PlaceholderAPI, Geyser and Floodgate are all optional. PVDC uses them if they are installed.

## Install

1. Download PVDC from one of the links below.
2. Put the JAR in your server's `plugins` folder.
3. Start the server. PVDC creates its files in `plugins/PlayerViewDistanceController/`.
4. Carry on with [First Steps](./how-to-use.md).

<a style={{paddingRight: 0.5 + 'em'}} href="https://modrinth.com/plugin/pvdc"><img alt="modrinth" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg" /></a>
<a style={{paddingRight: 0.5 + 'em'}} href="https://www.curseforge.com/minecraft/bukkit-plugins/pvdc"><img alt="curseforge" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/curseforge_vector.svg" /></a>
<a style={{paddingRight: 0.5 + 'em'}} href="https://hangar.papermc.io/Wyzebb/PlayerViewDistanceController"><img alt="hangar" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/hangar_vector.svg" /></a>

:::warning[Already using 2.x.x?]
Back up `plugins/PlayerViewDistanceController/` and read [Updating from 2.x.x](../migrating/from-2.md) before you replace the JAR.
:::

## Files

| File | What it's for |
| --- | --- |
| `config.yml` | [Main settings](../config/config.yml.md) |
| `messages.yml` | [All messages and menu text](../config/lang.md) |
| `ping-mode.yml` | [Ping mode](../modes/ping.md) |
| `dynamic-mode.yml` | [Dynamic mode](../modes/dynamic.md) |
| `pvdc-data.db` | [Player data](../config/storage.md), when using SQLite |

New settings are added to these files automatically when you update PVDC, and your values are kept.
