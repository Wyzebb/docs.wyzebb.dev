---
sidebar_position: 2
---

# Reload Command

### Why was it removed?
- The reload command had no effect as it reloaded the main config file, but these values were never actually used.
- `/pvdc reload` is back in v3.x.x and works properly. See **[how to update](../migrating/to-3.md)**. In v2.x.x, restart the server after changing the config.