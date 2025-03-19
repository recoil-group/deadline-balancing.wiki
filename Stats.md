This page will explain each of Deadline's attachment stats.

## Weight

The weight of a weapon, in abritrary Deadline weight units.

Your total loadout weight (both weapons + utility items) determines how fast your character's movement speed and movement stamina.

**_Lower value = sprint faster and for longer_**

### Why not real units?

Attachment weight was most likely based off of kilograms originally, but since then so many attachments have been added that this unit is no longer followed. We try to add reasonable weights, but do not use accurate real life weights for balancing purposes.

### Notes & tips

- All loadouts have a base weight of 0.2.
- You can remove your secondary weapon and grenades to reduce weight.
- Weight DOES NOT affect recoil or ADS speed.

## Ergonomics

Ergonomics (ergo) affects various weapon handling traits:
- **ADS speed**: time to aim down sights.
- **Reload speed**: time to reload your weapon.
- **Equip speed**: time to switch to this weapon.
- **Aim stamina**: how long you can stay aimed in before weapon sway.

### How it works

Think of the ergonomics number as a percentage. 0 being the worst, and 100 being the best. For example, let's say the M4 has a minimum ADS time of 0.2 seconds, and a maximum of 0.6 seconds (each weapon has unique min/max values).
- 0 ergo = 0.6s ADS time
- 50 ergo = 0.4s ADS time
- 100 ergo = 0.2s ADS time.

### Notes & tips

- Ergonomics is capped at 0 and 100 (values outside this range have no effect). 
- Ergonomics is often considered the most important stat by skilled players.

## Recoil

Recoil is how much your gun moves after shooting. 

There are two recoil stats: 

- **Vertical recoil**: up and down movement.
- **Horizontal recoil**: side-to-side movement.

_**Lower values = less recoil**_.

### How it works

Average recoil is the average of vertical and horizontal recoil, and determines the overall amount of recoil. 

Similar to ergo, the average acts as a percentage between min and max values of various recoil properties such as camera recoil, knockback, rotation recoil, roll recoil, etc. Each gun has their unique min/max values for these properties, resulting in recoil patterns that feel different.

The vertical and horizontal recoil stats also determine the recoil direction/angle, regardless of the amount of recoil. However, there is still some randomness in each shot.

- High vertical relative to horizontal = less sideways/diagonal jumps, more vertical jumps.
- High horizontal relative to horizontal = more sideways/diagonal jumps, less vertical jumps.

### Notes & tips

- Reducing horizontal recoil is more important, because it is harder to control than vertical recoil.
- While you should focus on horizontal, decreasing your average recoil is also important as well.

## Damage

The amount of damage per shot. All players have 100 health.

Refer to the damage graph in the editor to see how much damage a weapon does. Different ammo types have different damage dropoff at range, so be sure to look at the whole damage graph and not just the number. Also, hitting different body parts results in different amounts of damage (click the buttons under the graph to view). 

Attachment damage stats can be seen as percentages. For example, if an attachment has 0.18 damage, that means it increases the weapon's damage by 18% (of the weapon's base damage). Base damage is not necessarily the default damage (7.62x51 rifles have 127 base damage, but most setups do 100 by default).

### Notes and tips

- Bullets can damage multiple body parts (so a bullet with 90 damage can kill in one shot if it hits both torso and arm).
- Focus on damage breakpoints, like 100 damage (1 shot kill), 50 damage (2 shot kill), 34 damage (3 shot kill), etc.
- Most fights happen at less than 300 studs, so it is pointless to increase your damage for extremely long ranges.

## Barrel Deviation

How far rounds can deviate from where they were aimed. Basically, how accurate a weapon is.

There are two values:
- **Average deviation**: the average amount of deviation, where most shots will land (white circle on the deviation graph).
- **Max deviation**: the maximum amount of deviation, the farthest away a shot can land (red circle on the deviation graph).

The deviation number in the stats of a specific attachment show how much it will modify the max deviation. For most guns, average deviation is 1/2 of max deviation (shotguns are the exception). 

### Notes and Tips

- Deviation gets worse at longer ranges, so focus on lowering it for sniper/marksman setups.

## Velocity

How fast bullets travel, measured in studs/s. 

Similar to weight, these values are meant to be reasonable, but not perfectly accurate to real life.

## Velocity Loss

The percentage of velocity lost over distance, measured at 1000 studs. 

## Penetration

How thick of a wall your bullets can travel through. Measured in studs. 

### Notes and tips

- Penetration is mainly affected by ammo type. 
- Penetration is also linked to velocity. You can increase penetration by increasing velocity.
- Different map objects can be easier or harder to penetrate, depending on the material.

## Suppression

How well your weapon can induce suppression effects for enemies if you shoot near them. 

Suppression percentages depend on caliber, so 50% suppression on an M4 is less than 50% suppression on a G3.

## Fire Rate

The maximum rate of fire of a weapon.

## Magazine Capacity

The total number of rounds you can shoot before reloading. 

## Price

The cost of an attachment in credits.