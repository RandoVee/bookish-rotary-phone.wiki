# THIS ASSUMES YOU ARE IN A `SoldierWeapon` TYPE

# Object
Most actually useful values fall under the subs of this, however there are still some things here.

InflictSelfDamage [Bool] - Should this damage the user?<br/>
GroundWeapon [Bool] - Used for stationary weapons placed on the ground. (EX: heal station)<br/>
RootedWeapon [Bool] - Used for rooted abilities. (EX: gatling, sunbeam)<br/>
BurrowedWeapon [Bool] - Used for Burrow.<br/>
HealerWeapon [Bool] - Used for Heal Beam.

## WeaponFiring/PrimaryFire
Most things will be found here

UnlimitedAmmoForAI [Bool] - Do AI have unlimited ammo with this weapon?

### Shot

SpawnDelay [Int] - Adds X amount of time before firing after being inputted.<br/>
NumberOfBulletsPerShot [Int] - Shoots that amount of bullets when the player clicks, like a burst.<br/>
NumberOfBulletsPerBurst [Int] - Shoots that amount of bullets when the gun shoots 1 bullet, like bullet stacking.

### FireLogic

RateOfFire [Int] - Rate of fire. The Higher the number the faster the shooting.<br/>
ReloadTime [Float] - Amount of time spent reloading.

### Ammo

MagazineCapacity [Int] - Ammo Count.<br/>
AutoReplenishMagazine [Bool] - Broken, likely left over.


### Overheat

