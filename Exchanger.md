# Exchanger
_Correct for build 399_
## Overview
The Exchanger is an RF powered item that can swap blocks in the world with blocks from your inventory. There are multiple tiers, matching some of Thermal Expansion's:
* Creative,
* Resonant,
* Redstone.

The Creative Exchanger does not require items to be in your inventory to replace them in the world, nor does it require energy to function.

Exchangers can store their constituent capacitor's amount of RF (The Resonant Exchanger can store 10 million RF and the Redstone Exchanger can store 2 million RF).

Harder blocks take more RF to break, as do blocks further away from the point of use. For example, by default, some a block of cobblestone ~8 blocks away takes approximately 6000 RF to break, whereas a block of obsidian the same distance away can take up to 12000 RF to break. These values can be tweaked in the Item configuration files.

## Recipes
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/exchangers.png)

### Redstone to Resonant Exchanger Upgrade
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/exchanger_redstone_upgrade.png)

## Usage
Shift and right-click on a block that does not have a Tile Entity, and is not 'soft' (one hit to break), to select it. A green outline is shown around a candidate block if it is suitable for exchange, otherwise a red line is shown.

By default, Page Up and Page Down will alter the affecting radius of the Exchanger. Shift + Page Up/Down will switch to the highest and lowest configurable ranges.

## Screenshots
### No block selected
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/exchanger_no_selection.png)

### Valid block hilighted
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/exchanger_valid_selection.png)

### Invalid block hilighted
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/exchanger_invalid_selection.png)

### Block selected
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/exchanger_block_selected.png)

## Radius hilighted
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/exchanger_radius_hilighted.png)

## Changes
* _Build 399_: Will now Silk Touch blocks by default
* _Build 394_: Will no longer exchange the last item in a stack when used by a Fake Player (eg Autonomous Activator)
* _Build 304_: Added upgrade recipe from Redstone to Resonant Exchanger
* _Build 269_: Made block exchange cost variable depending on the radius and type of block