azgunfireammo.lua is a version of GunFire that uses an internal ammo count. It is used in azgunfireammo.weaponability, added to the ability table under type azgunfireammo. It is intended for use with a reload ability, such as azreload.weaponability.

Currently, relevant properties are defined in the .activeitem, outside of the ability parameters. This is so that the fire and reload abilities can access these without communicating.


### Parameter: cursorMode

_"cursorMode" : string or int,_

Values: "none", "anim", "curs" or 0, 1, 2

Determines the cursor type. Will default to 0. 
Mode 1 requires an animationscript for functionality. 

## Parameter: cursorDir, cursorDir1, cursorDir2
_"cursorDir" : string_

Determines cursor path. Currently different values so I can keep them all present in the file for testing. Determines the cursor path for each respective cursor mode. Mode 1 should be path to folder, ex "/cursors/anim/6/", whereas Mode 2 should be path to filename without quantity suffix or extension, ex "/cursors/6/azreticle".