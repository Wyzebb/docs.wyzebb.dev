---
sidebar_position: 1
---

# Introduction

![Banner](https://i.ibb.co/p1fVk8s/Banner-min.webp)
<p>
    <a style={{paddingRight: 0.5 + 'em'}} href="https://modrinth.com/plugin/pvdc"><img alt="modrinth" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg" /></a>
    <a style={{paddingRight: 0.5 + 'em'}} href="https://github.com/sponsors/Wyzebb"><img alt="ghsponsors-singular" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/donate/ghsponsors-singular_64h.png" /></a>
    <a style={{paddingRight: 0.5 + 'em'}} href="https://ko-fi.com/wyzebb"><img alt="kofi-plural" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/donate/kofi-plural_vector.svg" /></a>
    <a style={{paddingRight: 0.5 + 'em'}} href="https://discord.gg/akbd8EPSgr"><img alt="discord-plural" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/social/discord-plural_vector.svg" /></a>
</p>

**Player View Distance Controller (PVDC)** lets you control the view distance of each player on a Paper or Folia server. Lower view distances mean fewer chunks for the server to load, tick and send, so you can give players the distance they need instead of using one number for everyone.

:::info[Which version is this for?]
These pages are for PVDC **3.x.x**. Use the version menu at the top of the page to read the 2.x.x docs. If you're updating, start with [Updating from 2.x.x](./migrating/from-2.md).
:::

## Features

- **Per-player view distances**: players can choose their own, and admins can override it with [commands](./usage/commands.md) or a [menu](./usage/menu.md).
- **Limits for ranks**: set a maximum for groups or players with [LuckPerms](./integrations/luckperms.md).
- **AFK limiting**: load fewer chunks around players who [aren't doing anything](./usage/afk.md).
- **Dynamic mode**: lower view distances while the [server is struggling](./modes/dynamic.md).
- **Ping mode**: lower a player's view distance while [their ping is high](./modes/ping.md).
- **Per-world view distances**: save a different one [for each world](./usage/per-world.md).
- **Bedrock support**: use a different default for [Bedrock players](./integrations/geyser.md).
- **Placeholders**: show view distances and AFK status with [PlaceholderAPI](./integrations/placeholderAPI.md).
- **Custom messages**: change or turn off [every message](./config/lang.md).
- **SQLite or MySQL**: player data is [saved in a database](./config/storage.md), with nothing to set up by default.
- **An API and events** for [other plugins](./developers/api.md).

## Where to start

1. [Install PVDC](./getting-started/installation.md).
2. Follow [First Steps](./getting-started/how-to-use.md) to set up the features you want.
3. Read [How View Distance Is Decided](./getting-started/priority.md) if a player's view distance isn't what you expect.

Need help? Ask on [Discord](https://discord.gg/akbd8EPSgr) or open a [GitHub issue](https://github.com/Wyzebb/PlayerViewDistanceController/issues).
