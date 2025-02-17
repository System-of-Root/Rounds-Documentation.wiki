The Gun mono is used both to allow the player to shoot, and also for cards to make changes to the player's gun stats.

# Functions:
_(private/internal functions will be documented eventually)_
## Public:

### AddAttackAction(Action action):void

Adds an action that will be triggered when the given gun is fired.

//Params:
* action: the action that will be added.

### Attack(float charge, bool forceAttack = false, float damageM = 1f, float recoilM = 1f, bool useAmmo = true):bool

Initiates the firing process of a player's gun. Called whenever the player presses the attack button.

//Params:
* charge: [0-1] The amount the gun is charged. Can be used to affect the number of projectiles shot, and the spread. Under normal circumstances, this should just be set to 1.
* forceAttack: Will cause the gun to fire even if it is on cool-down or reloading.
* damageM: A multiplier applied to the base damage of the gun.
* recoilM: Has no effect.
* useAmmo: If false, the player's ammo will not be reduced when firing.  

### BulletInit(GameObject bullet, int usedNumberOfProjectiles, float damageM, float randomSeed, bool useAmmo = true):void

Sets up the bullet's initial information and stats after it is fired.

//Params:
* bullet: The GameObject representing the bullet that was fired.
* usedNumberOfProjectiles: Used to reduce the the amount of screen shake when multiple bullets are fired from a single attack.
* damageM: See [Gun::Attack](https://github.com/System-of-Root/Rounds-Documentation/wiki/Gun-Class#attackfloat-charge-bool-forceattack--false-float-damagem--1f-float-recoilm--1f-bool-useammo--truebool).
* randomSeed: [0-1] Used to slightly randomize the bullet's initial velocity. This will do nothing if the gun as no spread. 
* useAmmo: See [Gun::Attack](https://github.com/System-of-Root/Rounds-Documentation/wiki/Gun-Class#attackfloat-charge-bool-forceattack--false-float-damagem--1f-float-recoilm--1f-bool-useammo--truebool).

### IsReady(float readuIn = 0f):bool

Indicates if the gun is/will be, off cool-down.  Note: this can return true even if the gun is reloading, as it only checks its cool-down.

//Params:
* readuIn: if set, the function will check if the gun will be off cool-down that many seconds from now.

### ReadyAmount():float

Returns the percent of the gun's cool-down that has been filled. Note: this value is not clamped, and therefor can go over 1.

## Internal/Private:

### ApplyPlayerStuff(GameObject obj):void

### ApplyProjectileStats(GameObject obj, int numOfProj = 1, float damageM = 1f, float randomSeed = 0f):void

### CheckIsMine():bool

### DoAttack(float charge, bool forceAttack = false, float damageM = 1f, float recoilM = 1f, bool useAmmo = true):void

### DoAttacks(float charge, bool forceAttack = false, float damageM = 1f, int attacks = 1, float recoilM = 1f, bool useAmmo = true):IEnumerator

### FireBurst(float charge, bool forceAttack = false, float damageM = 1f, float recoilM = 1f, bool useAmmo = true):IEnumerator

### getShootRotation(int bulletID, int numOfProj, float charge):Quaternion 

### OnDestroy():void

### RemoveAttackAction(Action action):void

### Start():void

### Update():void

# Fields:

## Public:

## Internal/Private:

## Unused/Non-functional:

* overheatMultiplier:float

* timeToReachFullMovementMultiplier:float

* smartBounce:int

* bulletPortal:int

* randomBounces: int

* waveMovement:bool

* teleport:bool

* spawnSkelletonSquare:bool

* explodeNearEnemyRange:float

* explodeNearEnemyDamage:float

* hitMovementMultiplier:float

* spreadOfLastBullet:float