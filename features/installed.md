---
title: "Installed mods"
parent: "Features"
nav_order: 1
---

# Installed mods

The **Installed** tab lists the Workshop items on the server and the mods inside them. The header shows the item
count, enabled mods and disk size.

## Rows

- Preview, title, Workshop ID, number of mods, size and last update.
- **Enabled** switch. For an item with several mods, expand the row to switch each mod.
- **⋯** menu: **Open in Steam**, **Remove** (removes the item with all its mods).

| Label | Meaning |
| --- | --- |
| **Downloads on next start** | Added, not downloaded yet. |
| **Update available** | Steam has a newer version. The server downloads it on its next start; until then, players with the new version cannot join. |
| **N missing requirements** | Click it for the fixes. See [Missing requirements](requirements.md). |
| **Build 41 only** | The mod has no Build 42 folder. |
| **Map** | The item has a map folder; it goes on the `Map=` line automatically. |

## Search and filters

Search by title or mod ID. Filters: **All**, **Enabled**, **Disabled**, **Updates**, **Problems**.

## Sorting

Sort the list by **Workshop item** (A to Z), **Size** or **Last updated**.

- On wide screens, click a column header. The first click on **Workshop item** and **Last updated** sorts ascending
  (A to Z, oldest first); the first click on **Size** sorts largest first. Click the same header again to reverse
  the order. The sorted column shows an arrow; other headers show no direction.
- On phones, the **Sort** control above the list opens a sheet with every order. Choose one and the sheet closes.
- **Server order** (**Restore server order** while a sort is active) returns to the order of the server's config.
  It is disabled while the list is already in server order.
- Items whose size or date is not known yet (shown as "—") always come after the others, whichever direction is
  chosen. Items that compare equal keep their server order.
- The filters and the search apply to the sorted list. Changing the sort scrolls the list to the top and announces
  the new order to screen readers.
- The sort only changes how the list is shown. It does not change the saved order, the [load order](load-order.md) or
  the staged changes. It is kept while you switch tabs and is reset when you leave the Mods page or reload it.
- Sorting needs no manage permission: users who can only view can sort too.

## Changes are staged

Switching, adding and removing change nothing on the server yet. The bar at the bottom counts the changes:
**Discard** drops them, **Apply changes** opens the [apply dialog](applying.md).

The list is read from the server's files through Wings and cached per item. The first scan of a large server runs in
the background; the page stays usable.
