azgunfireammo.lua is a version of GunFire that uses an internal ammo count. It is used in azgunfireammo.weaponability, added to the ability table under type azgunfireammo. It is intended for use with a reload ability, such as azreload.weaponability.

Currently, relevant properties are defined in the .activeitem, outside of the ability parameters. This is so that the fire and reload abilities can access these without communicating.

This ability requires my gun.lua at "/scripts/weapon/gun.lua". I think.  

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