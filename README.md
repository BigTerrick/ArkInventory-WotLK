# ArkInventory for WotLK 3.3.5a

ArkInventory 3.02.54 for World of Warcraft: Wrath of the Lich King (3.3.5a), with bug fixes.

ArkInventory replaces the default bag, bank and guild bank windows with configurable, category-based windows. This repository holds the last release that supports 3.3.5a (**3.02.54 BETA 17-00-Cataclysm**), with fixes for bugs found while using it on 3.3.5a servers.

> **Credit:** ArkInventory is written and maintained by **Arkayenro**. All original code is © Arkayenro, all rights reserved. This is an unofficial copy kept for the 3.3.5a client, and is not affiliated with or supported by the original author. For current versions of WoW, get ArkInventory from [CurseForge](https://www.curseforge.com/wow/addons/ark-inventory).

![ArkInventory bag window](screenshots/bags.png)

## How it works

ArkInventory's windows are built from "virtual bars". Every item gets a category, and you assign categories to bars, so each kind of item shows up on the bar you want. A window can have as many bars as you like, though screen space sets a practical limit.

Items get a default category from several sources: your professions, tooltip scanning, the item's basic type and subtype, and PeriodicTable. You can override that default by assigning an item to a category yourself, or by writing a rule that matches one or many items.

## Features

- Window width and height you can set yourself
- Separate keybindings for each location (bags, bank, guild bank and so on) for quick viewing
- Assign items to a category of your choice, overriding the default
- Assign categories to the bar of your choice
- Unlimited number of bars
- Sort each bar differently if you want
- Set how many bars appear per row
- Rules: custom categories built from formulas such as `outfit("Heal")`, `sb() and ilvl(200, 300)`, `type("armor") and subtype("plate")`

| Searching | Guild bank |
|---|---|
| ![Search highlighting matching items](screenshots/bags-search.png) | ![Guild bank window](screenshots/guild-bank.png) |

## Installation

1. Download this repository: click **Code**, then **Download ZIP**. You can also get it from [Warperia](https://warperia.com/addon-wotlk/arkinventory-2/), listed as "ArkInventory - Updated".
2. Unzip it. You'll get a folder called `ArkInventory-WotLK-main`. Don't copy that folder itself into AddOns.
3. Open `ArkInventory-WotLK-main` and copy the **`ArkInventory`** and **`ArkInventoryRules`** folders from inside it into `World of Warcraft\Interface\AddOns\`.
   When you're done, this file should exist: `Interface\AddOns\ArkInventory\ArkInventory.toc`
4. If you already use ArkInventory 3.02.54, replace the two existing folders. Your settings are kept.
5. If this is a new install, restart the game completely. WoW only finds new addons at startup. If you only replaced existing folders, `/reload` is enough.

## Key bindings

1. Press **Escape** to open the game menu.
2. Click **Key Bindings**.
3. Scroll down to **AddOns > ArkInventory**.
4. Bind the keys you want to use.

## Fixes in this version

### `outfit()` rules put bank items in the wrong category

**Symptom:** a rule such as `outfit("Heal")` doesn't catch items in your bank. They land on a lower-priority rule's bar instead (for example `sb() and ilvl(138, 500)`), even though the outfit rule has a lower order number. Editing any rule and clicking **Accept**, without changing anything, puts them in the right place until the next reload or bank visit.

**Cause:** when Outfitter is loaded, `outfit()` asked *only* Outfitter and never checked the built-in equipment manager, even for sets Outfitter syncs with it. Outfitter isn't ready yet when the bank first opens, so bank items failed the outfit check and fell through to the next matching rule. ArkInventory caches each item's rule result, so the wrong category stayed until something cleared the cache. Editing a rule clears it, which is why Accept "fixed" it.

**Fix** (in `ArkInventoryRules\ArkInventoryRules.lua`):

- `outfit()` now checks the built-in equipment manager **first**, by item ID. This works as soon as you log in and whether or not the bank is open. If the item isn't in a built-in set with that name, it then asks Outfitter (or ItemRack) as before.
- For outfits that exist only in Outfitter, rule results are cleared and items re-sorted once when Outfitter finishes starting up, and again about 1.5 seconds after the bank opens. Outfitter-only outfit items in the bank may shuffle into place a moment after the bank opens.
- Fixed a missing variable (`fn`) used in the outfit functions' error messages.

## Sources

- Original release: [CurseForge, ArkInventory 3.02.54 BETA 17-00-Cataclysm](https://www.curseforge.com/wow/addons/ark-inventory/files/all?page=1&pageSize=50&version=3.3.5&gameVersionTypeId=517&showAlphaFiles=hide), file ID 458795, uploaded 2010-10-12 by Arkayenro (supports 3.3.5 and 4.0.1)
- Same original version on [Warperia](https://warperia.com/addon-wotlk/arkinventory/)
- This fixed version on Warperia: [ArkInventory - Updated](https://warperia.com/addon-wotlk/arkinventory-2/)
- The first commit in this repository is the unmodified upstream code, tagged `v3.02.54-beta-17-00-cataclysm`. Every change since then is in its own commit.
