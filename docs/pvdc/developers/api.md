---
sidebar_position: 1
---

# API and Events

PVDC has a small API for reading and updating view distances, and events for reacting to changes. See the [Javadocs](https://javadoc.io/doc/dev.wyzebb/PlayerViewDistanceController) for every method and event.

## Add PVDC to your project

PVDC is on [Maven Central](https://central.sonatype.com/artifact/dev.wyzebb/PlayerViewDistanceController), so you don't need to add a repository for it. Your project also needs the Paper API.

```xml title="pom.xml"
<dependency>
    <groupId>dev.wyzebb</groupId>
    <artifactId>PlayerViewDistanceController</artifactId>
    <version>3.0.0</version>
    <scope>provided</scope>
</dependency>
```

Then add PVDC to your `plugin.yml`, using `depend` instead if your plugin can't work without it:

```yaml title="plugin.yml"
softdepend:
  - PlayerViewDistanceController
```

## Methods

The methods are in `dev.wyzebb.playerviewdistancecontroller.api.PVDC`.

```java
// From saved data and permissions, without AFK, client settings or performance modes
int distance = PVDC.getViewDistance(player);

// The view distance in use now, from Paper
int applied = player.getViewDistance();

// Work out and apply the player's view distance again
ViewDistanceUtility.ViewDistanceResult result = PVDC.recalculate(player);
if (result.wasAfkLimited()) {
    // ...
}
```

Call them on the thread that owns the player. On Paper that is the main thread, and on Folia it is the player's region.

`recalculate` returns the new and previous view distances, and whether permissions, the client's settings, dynamic mode, ping mode or being AFK lowered it.

## Events

The events are in `dev.wyzebb.playerviewdistancecontroller.events`. They are sent after the change, so they can't be cancelled.

| Event | When it happens |
| --- | --- |
| `PlayerViewDistanceChangeEvent` | PVDC changed the view distance a player has |
| `PlayerPingModeChangeEvent` | Ping mode was turned on or off for a player |
| `PlayerPreferenceResetEvent` | A player's saved data was reset. The player may be offline |
| `PVDCReloadEvent` | `/pvdc reload` finished |

```java
@EventHandler
public void onViewDistanceChange(PlayerViewDistanceChangeEvent event) {
    getLogger().info(event.getPlayer().getName() + ": "
            + event.getPreviousDistance() + " -> " + event.getNewDistance());
}
```
