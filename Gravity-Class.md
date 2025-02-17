The Gravity mono is one of the monos used to control the player's gravity.

# Functions: 

## Private: 

### FixedUpdate():void

This function is what applies the gravity force to the player

### Start():void

This function sets "rig" and "data"

# Fields: 

## Public:

* gravityForce:float - The base force of the gravity

* exponent:float - How much the gravity increases overtime when the player is midair

## Private: 

* rig:PlayerVelocity - Used to add the gravities force onto the player and get the player's mass

* data:CharacterData - Used to make sure the player isnt grounded or touching a wall for the exponential gravity