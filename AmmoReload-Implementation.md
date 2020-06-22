Reload is an ability used alongside AmmoGunFire to reload the weapons rounds. One reload ability is currently added to the global ability table: "azreload". 

"reloadQuantity"
"reloadAdditive"

## Eject Properties
### "eject"
_"eject" : bool_ 

Toggles eject functionality

### "ejectOffset"
_"ejectOffset" : [float, float]

Pretty sure this does nothing rn

### "ejectPart"
_"ejectPart" : string"_

Specifies an animation part. This animation part should have a property called "ejectPos" with a vec2, ex {"ejectPos" : [x, y]}. This is so that the position will inherit all transforms.  


### "ejectRotate"
_"ejectRotate" : float_

This will rotate the ejected projectiles by x degrees.

### "projectileType"
_"projectileType" : string_

Define a projectile to be ejected.

### "projectileCount"
_"projectileCount" : int_

Specify a quantity of projectiles to be ejected.

## Stance Properties
This ability uses my revolutionary animArbitrary stance system. Currently it needs some manual direction from the weaponability.

### "reloadStanceChain"
_"reloadStanceChain" : string_

Name of the main animation stance chain. Reload animation will iterate through stances with this name followed by an int starting from 0.

### "terminateIteration"
_"terminateIteration" : int_

Specifies the stance iteration at which to terminate.
 
### "reloadIteration"
_"reloadIteration" : int_

Specifies the stance iteration at which to perform the reload function.
