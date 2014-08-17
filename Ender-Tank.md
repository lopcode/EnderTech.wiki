# Ender Tank
_Correct for build 267_
## Overview
The Ender Tank is a multiblock cuboid with a hollow interior, that makes use of Tesseracts and other Thermal Expansion items, as well as energy, to store large amounts of fluid in a relatively small space.

By default it can store 64 buckets per interior block, though this is configurable.

## Caution
Upgrading tanks is still a work in progress. It will probably work, but be very careful when joining two structures together. If you find you can't place an Ender Tank block down next to another one, it means both structures have data in them, and placing the block would destroy one of them. If you can duplicate, or lose tank contents unexpectedly, please let me know.

## Modifying Existing Tanks
Ender Tanks will transfer their contents up to the last remaining block in a previously formed structure. Be warned - this means that if you split a tank in half, one half will contain nothing and the other half will contain the previous contents, even though it's not formed yet. Right click the tank to find out which half the contents got transferred to before you break it completely!

## Components
A tank has the following requirements in order to assemble:
* It must be a cuboid,
* It must have dimensions of 3x3x3 to 8x8x10,
* The structure must consist of:
 * Ender Tank Frames for the frame,
 * One Ender Tank Controller in the frame (in place of one of the frames),
 * At least one Ender Tank Valve anywhere except the interior,
 * At least one Ender Tank Energy Input anywhere except the interior
 * Either Ender Tank Frames or Ender Tank Glass for the sides,
 * The interior must be hollow.

## Usage
You must supply it with RF in order to input or output fluid. The rate is currently 1 RF per mB - meaning a standard Thermal Expansion Dynamo can power 1.6 buckets of change every second (20 ticks). If you don't have enough energy to extract fluid, it will simply taunt you.

### Ender Tank Frame
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/frame.png)

### Ender Tank Valve
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/valve.png)

### Ender Tank Energy Input
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/energy_input.png)

### Ender Tank Controller
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/controller.png)

### Ender Tank Glass
![](https://github.com/Drayshak/EnderTech/blob/master/recipes/glass.png)

## Example
![](https://github.com/Drayshak/EnderTech/blob/master/screenshots/ender_tank_small.png)

## Changes
* _Build 267_: Some important changes were made to make upgrading tanks safer
* _Build 221_: Made it possible to put Valves and Energy Inputs anywhere in the outer structure