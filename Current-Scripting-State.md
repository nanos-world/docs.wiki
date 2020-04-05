# WIP

## Scripts folder structure:

* NanosWorldServer.exe
* Packages/
    * Server
        * Index.lua
        * OtherFiles.lua
    * Client
        * *.lua
    * Shared
        * *.lua

## Classes:

### Shared
**Vector**
* X
* Y
* Z

**Rotator**
* Pitch
* Yaw
* Roll

**Color**
* R
* G
* B

_Consider the parameter only for set's Methods yeah i'm lazy_
### Server

**Weapon**
* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* Get/SetAmmoClip(number)
* Get/SetAmmoBag(number)
* BaseDamage - _property/number_
* ClipCapacity - _property/number_

**Player**
* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)

**Grenade**
* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* BaseDamage - _property/number_
* MinimumDamage - _property/number_
* DamageInnerRadius - _property/number_
* DamageFalloff - _property/number_
* TimeToExplode- _property/number_

**Prop**
* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)

**Vehicle**
* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetBodyColor(Color)
* SetBodyRoughness(number)
* SetGlassColor(Color)
* SetGlassOpacity(number)
* SetLightColor(Color)


**Server**

