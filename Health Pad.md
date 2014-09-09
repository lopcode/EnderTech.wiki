# Health Pad
_Correct for build 338_
## Overview
The Health Pad is an RF powered block that heals all healable entities (including mobs) half a heart at a time, with different rates for each tier, as well as a little randomness.

There are multiple tiers, matching some of Thermal Expansion's:
* Creative,
* Resonant,
* Redstone.

It has fancy particle effects. You can also rotate them with a wrench. Potatoes may have adverse effects on the functioning of the Health Pad.

## Recipes
### Redstone Health Pad
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/health_pad_redstone.png)

### Resonant Health Pad
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/health_pad_resonant.png)

## Usage
You can orient it any way you want, and it will activate when a player is within two blocks of the front face of the block. It automatically activates and deactivates based on whether there's an item to charge in your inventory (armour included).

There is an additional energy cost of between 50% (> 1 block away) and 0% (~ 0.5 blocks away). There is no additional cost, for example, if you're standing directly underneath, or directly on top of, a Health Pad.

By default a Redstone Health Pad will heal half a heart roughly every two seconds, a Resonant Health Pad every second and a Creative Health Pad twice a second.

The default cost per half a heart is 192000 RF. This means the Resonant Health Pad can fully heal a player roughly twice, and a Redstone Health Pad roughly half (assuming you don't continue to charge it). It takes approximately 30 seconds to fully heal a player with a Resonant Health Pad. The cost per half a heart is configurable.

## Screenshots
### All tiers of Health Pad
![](https://i.imgur.com/9suKSmk.jpg)

##Changes
* _Build 338_: Added the Health Pad
