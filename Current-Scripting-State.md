# WIP

**Sample Code of how to Spawn/Destroy and Possess Character for Players:**

```lua
-- List of Start Locations to spawn (like player_start)
startLocations = {
	Vector(-2006.000000, 8287.000000, -200.000000),
	Vector(-4701.000000, 7058.000000, 236.000000),
	Vector(7065.000000, 5516.000000, 192.000000),
	Vector(4084.000000, 8175.000000, 238.000046),
	Vector(-4661.070801, -688.318481, 295.228271),
	Vector(9349.953125, -776.581421, 215.060547),
	Vector(6221.000000, -7602.000000, 197.000000),
	Vector(344.223877, -4713.804199, 517.179199),
	Vector(-2352.433594, -6579.508789, 313.297119),
	Vector(-7831.000000, -7635.000000, 197.000000),
	Vector(-9481.000000, -2884.350830, 185.215271),
	Vector(-8014.036621, -754.221375, 394.598022),
	Vector(-9400.706055, 3869.706299, 186.855911),
	Vector(-5850.000000, 8164.000000, 222.000046),
	Vector(-2050.000000, 6654.000000, 228.000000),
	Vector(-1207.603516, 5056.930176, 235.285980),
	Vector(3760.009277, 10620.053711, 119.038712),
	Vector(3143.985352, 8324.702148, 248.355957),
	Vector(6910.936035, -1799.466309, 267.055115),
	Vector(1569.594360, -10662.000000, 216.248596),
	Vector(-4014.836670, -4764.884766, 713.900269)
}

-- Returns a random Start Location
function getRandomStartLocation()
	return startLocations[math.random(#startLocations)]
end

-- Called when Players connect to the server
Player:on("Spawn", function(player)
	-- Gets a Initial Location for the Character (it will always respawn at this position passed through the 
	-- constructor, you can change this with SetInitialLocation)
	local initialLocation = getRandomStartLocation()
	
	-- Spawns a Character
	local newChar = Character(initialLocation)
	
	-- Possess the new Character
	player:Possess(newChar)
end)

-- Called when Character respawns
Character:on("Respawn", function(character)
	-- Pick a random location
	local location = getRandomStartLocation()
	
	-- Sets the Initial Character's Location (location where the Character will spawn). After the Respawn event, a 
	-- call for SetLocation(InitialLocation) will be triggered. If you always want something to respawn at the same 
	-- position you do not need to keep setting SetInitialLocation, this is just for respawning at random spots
	character:SetInitialLocation(location)
end)

-- Called when Player unpossess a Character
Player:on("UnPossess", function(player, character, bIsPlayerDisconnecting)
	-- If Player is disconnecting from the server, destroys it's Character
	if (bIsPlayerDisconnecting) then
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
* Get/SetInitialLocation(Vector)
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

* .on("Grab", Prop, Character)
* .on("UnGrab", Prop, Character)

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