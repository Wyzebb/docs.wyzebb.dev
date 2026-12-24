---
sidebar_position: 2
---

# Updating from 1.x.x

Update to 2.3.3 first, then to 3.x.x. PVDC 3.x.x can move settings and data over from 2.3.3, but not from 1.x.x.

1. Stop the server and back up the whole `plugins/PlayerViewDistanceController/` folder.
2. Follow the 2.x.x guide for your version:
   - [1.8.0 to 1.9.0](/docs/pvdc/2.x.x/migrating/1.8.0)
   - [1.3.0 to 1.7.1](/docs/pvdc/2.x.x/migrating/1.3.0)
   - [1.0.0 to 1.2.0](/docs/pvdc/2.x.x/migrating/1.0.0)
3. Start the server once with 2.3.3 and check that it works.
4. Stop the server and take a second backup, so you can go back to 2.3.3 if you need to.
5. Follow [Updating from 2.x.x](./from-2.md).

If you don't have much to keep, it's easier to delete the `plugins/PlayerViewDistanceController/` folder and [install 3.x.x](../getting-started/installation.md) from scratch.
