# WIP

## Console Commands:
`package run [package_name] [lua_code]`

`package reload [package_name]`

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
* X, Y, Z

**Rotator**
* Pitch, Yaw, Roll

**Color**
* R, G, B

**Package** - _namespace_
* GetName()
* Require() _to include new .lua files_

ex: `Package.Require("my_lua_2_.lua")`

**NanosWorld** - _namespace_

* Player[] GetPlayers()
* Vehicle[] GetVehicles()
* Prop[] GetProps()
* Weapon[] GetWeapons()

ex: `NanosWorld.GetPlayers()`

ALL Actors trigger the following events 
* .on("Spawn", _entity_)
* .on("Destroy", _entity_)

MOST of entities have `entity:Destroy()`

_Consider the parameter only for set's Methods yeah i'm lazy_
### Server

**Weapon**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* Get/SetAmmoClip(number)
* Get/SetAmmoBag(number)
* BaseDamage - _property/number_
* ClipCapacity - _property/number_

* .on("PickUp", Weapon, Character)
* .on("Drop", Weapon, Character)

ex: `wep:SetLocation(Vector(1, 2, 3))`

ex: `Weapon:on("PickUp", function(wep, pla) my_code_here... end)`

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

**Character**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* PickUpWeapon(Weapon)
* PickUpGrenade(Grenade)
* PickUpItem(Item)
* Drop()
* SetRagdollMode(bool)
* SetViewMode(number) - 0-3
* RandomizeCustomization()

* Health - property, sets under 0 will kill, sets above 0 will respawn

* .on("PickUpItem", Character, Item)
* .on("DropItem", Character, Item)
* .on("EnterVehicle", Character, Vehicle)
* .on("LeaveVehicle", Character, Vehicle)
* .on("Respawn", Character)
* .on("TakeDamage", Character, number, string) - Damage, BoneName


**Prop**

* Get/SetLocation(Vector)
* Get/SetRotation
(Rotator)

**Vehicle**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetBodyColor(Color)
* SetBodyRoughness(number)
* SetGlassColor(Color)
* SetGlassOpacity(number)
* SetLightColor(Color)


**Server**

* .on("Start")
* .on("Stop")
* .on("Tick")
