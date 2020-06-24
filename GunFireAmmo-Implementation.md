azgunfireammo.lua is a version of GunFire that uses an internal ammo count. It is used in azgunfireammo.weaponability, added to the ability table under type azgunfireammo. It is intended for use with a reload ability, such as azreload.weaponability.

Currently, relevant properties are defined in the .activeitem, outside of the ability parameters. This is so that the fire and reload abilities can access these without communicating.

This ability requires my gun.lua at "/scripts/weapon/gun.lua". I think.  

## Chamber Settings

Currently I am implementing this for a pump-action behavior. Now that I've gotten this far, I wonder if perhaps this was overly complicated. Maybe instead, just an optional transition into an animation chain? The possibility of anim cancelling isn't really worth worrying about. 

chamberMode determines chambering behavior.
0: ignore chambering
1: single chamber mode

chamberAuto determines chamber action.
0: normal
1: move into chamber action after firing

chamberStatus is the status of the chamber
0: loaded
1: spent
2: clear

## Ammo Settings

ammoMode determines ammo behavior.
0: ignore ammo

### Parameter: maxRounds
_"maxRounds" : int_

Determines maximum rounds

### Parameter: rounds
_"rounds" : int_

Determines currently loaded rounds. Will default to maxRounds if not defined. Define if you want the weapon to be unloaded when first crafted, such as if in the future I add a system to consume items when reloading. This value is overwritten by the script and stored in the instance.

## Cursor Settings

### Parameter: cursorMode

_"cursorMode" : string or int,_

Values: "none", "anim", "curs" or 0, 1, 2

Determines the cursor type. Will default to 0. 

Mode 0 sets the cursor. 

Mode 1 requires an animationscript for functionality. It selects an image by path and frame by current rounds, and uses an animation script to draw this image frame near the cursor. This allows for any cursor to be used with the ammo display. However, there is a slight lag to the drawable which results in it trailing the cursor slightly. Mode 1 sets the cursor to cursorDir0.

Mode 2 sets the cursor. It selects a .cursor by path + current rounds. I use a python script to generate the .cursor variants, which use frames from a sheet of all cursor state. Because there can only be one cursor, this mode cannot be used for dual-wielding without assistance from a drawable.

Additional parameters for configuring Mode 1:
* _"cursorAnimOffset" : float[]_ offsets drawable by [x, y]
* _"cursorAnimScale" : float_ scales drawable

### Parameter: cursorDir0, cursorDir1, cursorDir2
_"cursorDir" : string_

Determines the cursor path for each respective cursor mode.
Dir 0 should be a .cursor, and is used by Mode 0 and Mode 1: ex "/cursors/azdefault.cursor"
Dir 1 should be an image with appropriate .frames file: ex "/cursors/anim/rev6/azreticle.png"
Dir 2 should be a path to filename without suffix: ex "/cursors/6/azreticle"

# Ability Properties
These go inside the ability config.

### Parameter: defaultHanded
_"defaultHanded" : string_

Values: "one", "two"

This value should be the same as "twoHanded" in the item file. "twoHanded", which is the current handedness, is overwritten by the Akimbo Altar to change handedness. They are compared by swapStance to check if the default or alternate stance set should by used.

### Gunfire Parameters

These are the normal GunFire parameters.

* fireTime
* baseDps
* energyUsage
* inaccuracy
* projectileCount