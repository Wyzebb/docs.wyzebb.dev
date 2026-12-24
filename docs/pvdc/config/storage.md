---
sidebar_position: 3
---

# Player Data and Storage

PVDC saves each player's own view distance, admin override and ping mode in a database. SQLite is used by default and needs no setup.

:::warning
Restart the server after changing any setting on this page. `/pvdc reload` doesn't apply them.
:::

## SQLite

```yaml title="plugins/PlayerViewDistanceController/config.yml"
storage-method: sqlite
sqlite-file: auto
```

`auto` saves to `pvdc-data.db` in the plugin's folder. You can use another path, which starts from the plugin's folder unless it is a full path.

## MySQL

This also works with MariaDB. Create an empty database first, along with a user that can create tables in it. PVDC creates the tables.

```yaml title="plugins/PlayerViewDistanceController/config.yml"
storage-method: mysql
db-host: localhost
db-port: 3306
db-database: pvdc
db-username: user
db-password: pass
```

If PVDC can't connect when the server starts, it turns itself off and shows the reason in the console. If the connection is lost later, it reconnects by itself.

:::caution[Several servers sharing a database]
Player data is loaded when a player joins and kept in memory until they leave. Changes made on another server only show up the next time the player joins.
:::

## Switching between SQLite and MySQL

Data isn't copied when you change `storage-method`. Back up `plugins/PlayerViewDistanceController/`, and your MySQL database if you use one, before you switch.

If you're updating from 2.x.x and want to use MySQL, start the server once to create the new settings. Then stop it, set up MySQL as above, rename `players-imported` back to `players` and start it again. The 2.x.x data is imported into MySQL.

## Turning off saving

```yaml title="plugins/PlayerViewDistanceController/config.yml"
save-player-data: false
```

No database is used. Players can still change their view distance, but it is forgotten when they leave.

## Viewing and editing data

- `/pvdc db <player>` shows what is saved.
- [Commands](../usage/commands.md) and the [menu](../usage/menu.md) are the safest way to change it.

If you edit the database directly, only do it while the player is offline. There are two tables:

| Table | Column | Meaning |
| --- | --- | --- |
| `users` | `player_uuid` | The player |
| | `ping_mode` | Whether ping mode is on |
| `vd_data` | `player_uuid` | The player |
| | `world` | The world's UUID, or `DEFAULT` when [`world-independent`](../usage/per-world.md) is off |
| | `vd` | The player's own choice, or `0` if not set |
| | `vd_admin` | The admin override, or `0` if not set |
