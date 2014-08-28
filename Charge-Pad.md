# Charge Pad
_Correct for build 309_
## Overview
The Charge Pad is an RF powered block that transmits energy in to items in your inventory (including your armour), and items on the ground, splitting it evenly between them.

There are multiple tiers, matching some of Thermal Expansion's:
* Creative,
* Resonant,
* Redstone.

It has fancy particle effects. You can also rotate them with a wrench. Potatoes may have adverse effects on the functioning of the Charge Pad.

## Recipes
### Redstone Charge Pad
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/charge_pad_redstone.png)

### Resonant Charge Pad
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/charge_pad_resonant.png)

## Usage
You can orient it any way you want, and it will activate when a player is within two blocks of the front face of the block. It automatically activates and deactivates based on whether there's an item to charge in your inventory (armour included).

There is a loss of between 50% (> 1 block away) and 0% (~ 0.5 blocks away). There is no loss, for example, if you're standing directly underneath, or directly on top of, a Charge Pad.

## Screenshots
### Vertical Charge Pad
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/charge_pad_vertical.png)

### Horizontal Charge Pad
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/charge_pad_horizontal.png)

### Charging Items
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/charge_pad_items.png)

##Changes
* _Build 309_: You can now rotate Charge Pads with compatible tools
* _Build 246_: Became stable. Items have their lifetime set to Integer.MAX when they get a charge
