azgunfireammo.lua is a version of GunFire that uses an internal ammo count. It is used in azgunfireammo.weaponability, added to the ability table under type azgunfireammo. It is intended for use with a reload ability, such as azreload.weaponability.

Currently, relevant properties are defined in the .activeitem, outside of the ability parameters. This is so that the fire and reload abilities can access these without communicating.


### Parameter: cursorMode

_"cursorMode" : string,_

Values: "none", "anim", "curs" | Default: "none"
