# WIP

**Sample Code:**

```lua
-- List of Start Locations to spawn (like player_start)
startLocations = {
    Vector(1, 2, 3),
    Vector(5, 3, 2)
}

-- Called when Players connect to the server
Player:on("Spawn", function(player)
    -- Spawns a Character
    local newChar = Character()
    
    -- Possess the new Character
    player:Possess(newChar)
end)

-- Called when Character respawns (spawn and/or respawn)
Character:on("Respawn", function(character)
    -- Pick a random start location
    local location = startLocations[math.random(#startLocations)]

    -- Sets the Initial Character's Location (location where the Character will spawn)
    character:SetInitialLocation(location)
end)

-- Called when Player unpossess a Character
Player:on("UnPossess", function(player, character, bIsPlayerDisconnecting)
    if (bIsPlayerDisconnecting) then
        -- Destroys the Character when player disconnects
        character:Destroy()
    end
end)
```

## Console Commands:
`package run [package_name] [lua_code]`

`package reload [package_name]`

## Scripts folder structure:

* NanosWorldServer.exe
* Packages/
    * My_Package_01/
        * Server/
            * Index.lua
            * OtherFiles.lua
        * Client/
            * *.lua
        * Shared/
            * *.lua

## Classes:

### Shared
**Vector**
* X, Y, Z

**Vector2D**
* X, Y

**Rotator**
* Pitch, Yaw, Roll

**Color**
* R, G, B, A

**Package** - _global variable_
* GetName()
* Require() _to include new .lua files_
* .on("Load")
* .on("Unload")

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

**Item**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* GetAssetName()
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()

* .on("PickUp", Item, Character)
* .on("Drop", Item, Character)

**Weapon**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* Get/SetAmmoClip(number)
* Get/SetAmmoBag(number)
* GetAssetName()
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()
* BaseDamage - _property/number_
* ClipCapacity - _property/number_


* .on("PickUp", Weapon, Character)
* .on("Drop", Weapon, Character)
* .on("Fire", Weapon, Character)

ex: `wep:SetLocation(Vector(1, 2, 3))`

ex: `Weapon:on("PickUp", function(wep, pla) my_code_here... end)`

**Player**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* GetPing()
* GetControlledCharacter()
* Possess(Character)
* UnPossess()

* .on("Possess", Player, Character)
* .on("UnPossess", Player, Character, bool bIsPlayerDisconnecting)

**Grenade**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* GetAssetName()
* BaseDamage - _property/number_
* MinimumDamage - _property/number_
* DamageInnerRadius - _property/number_
* DamageFalloff - _property/number_
* TimeToExplode- _property/number_
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()
* .on("Explode", Grenade, Character)
* .on("Throw", Grenade, Character)
* .on("PickUp", Grenade, Character)
* .on("Drop", Grenade, Character)

**Character**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* PickUpWeapon(Weapon)
* PickUpGrenade(Grenade)
* PickUpItem(Item)
* Drop()
* GetVehicle()
* GetPlayer()
* SetRagdollMode(bool)
* IsInRagdollMode()
* SetViewMode(number) - 0-3
* GetViewMode()
* RandomizeCustomization()
* LeaveVehicle()
* EnterVehicle(Vehicle, int Seat)
* SetMovementEnabled(bool)
* IsMovementEnabled()
* SetMorphTarget(number ID, number Value)
* SetScalarParameter(number ID, number Value)
* SetVectorParameter(number ID, Vector Value)
* GetMorphTarget(number ID)
* GetScalarParameter(number ID)
* GetVectorParameter(number ID)
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()

* Health - property, sets under 0 will kill, sets above 0 will respawn

* .on("PickUpItem", Character, Item)
* .on("DropItem", Character, Item)
* .on("EnterVehicle", Character, Vehicle)
* .on("LeaveVehicle", Character, Vehicle)
* .on("Respawn", Character)
* .on("Death", Character)
* .on("TakeDamage", Character, number, string) - Damage, BoneName
* .on("Fire", Character, Weapon)
* .on("Possessed", Character, Player)
* .on("UnPossessed", Character, Player, bool bIsPlayerDisconnecting)

**Prop**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* GetAssetName()
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()

**Vehicle**

* Get/SetLocation(Vector)
* Get/SetRotation(Rotator)
* SetInitialLocation(Vector)
* GetAssetName()
* Set/GetBodyColor(Color)
* Set/GetBodyRoughness(number)
* Set/GetGlassColor(Color)
* Set/GetGlassOpacity(number)
* Set/GetLightColor(Color)
* GetPassengers()
* GetPassenger(Seat)
* Horn(bool)
* SetCollision(number) - 0-2 (0 Normal, 1 StaticOnly, 2 NoCollision)
* GetCollision()

**Server**

* .on("Start")
* .on("Stop")
* .on("Tick")



## Character's Morph Targets

* 0	nose1
* 1	nose2
* 2	brows
* 3	mouth
* 4	fat
* 5	nose3
* 6	chin
* 7	face
* 8	nose4
* 9	skinny
* 10	jaw
* 11	brows2
* 12	angry
* 13	smirk
* 14	smirk2
* 15	smirk3
* 16	smile
* 17	nose6
* 18	jaw_forward
* 19	lips
* 20	lips2
* 21	mouth_wide
* 22	eyes1
* 23	eyes2
* 24	eyes3
* 25	eyes4
* 26	eyes_retraction
* 27	lips3
* 28	eyes5
* 29	nose7
* 30	forehead
* 31	bodyfat

## Character's Scalar Parameters

* 0	BaseColorPower
* 1	Muscular

## Character's Vector Parameters

* 0	SkinTone
* 1	LipstickTint
* 2	BrowsTint
* 3	BlushTint
* 4	EyeShadowTint
* 5	UnderwearTint
* 6	HairTint