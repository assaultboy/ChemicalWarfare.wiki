# Users
There are three generalized chemical types in this mod. The difference between the three mainly comes down to the level of protection needed to mitigate them, the speed at which they contaminate units, and the permanence of the effects.

### CS Gas
CS gas (sometimes referred to as tear gas) is used as a riot control agent. It is non-permanent and non-lethal (Ie. Units will not die and once they leave the gas all side effects will subside quickly).
CS gas can be mitigated with just a gasmask (In the future lower forms of protection will be available such as bandanas or goggles).
By default this gas is white, however this may be changed via CBA settings.

### Asphyxiant Gas
Asphyxiants use the lungs as their primary means of attack. They cause lasting damage to exposed units.
Asphyxiants can be mitigated with just a gasmask.
By default this gas is green, however this may be changed via CBA settings.

### Nerve Agent
Nerve agents attack the nervous system directly through contact. These cause lasting damage to exposed units.
Nerve agents can be mitigated with a gasmask, hood, and chemical suit. Note that if neither the equipped mask or suit has a hood, units will not be protected fully from a nerve agent as the neck is exposed.
Also note that though a mask may not fully protect a unit, it will somewhat slow the effects of nerve agent due to the protection of the mouth and nose.
By default this gas is pink, however this may be changed via CBA settings.

***

# Mission Makers
## Chemical Types
### CS Gas
Type: `0`  
Protection Level Required: `0`

### Asphyxiant
Type: `1`  
Protection Level Required: `1`

### Nerve Agent
Type: `2`  
Protection Level Required: `2`

## Spawning Gas
To spawn gas via script use the function `CBRN_fnc_spawnMist` with the following parameters:  
* Position: The position to spawn the gas at
* Radius: The radius of the gas cloud (This is only for the horizontal spread)
* Lifetime: How long the cloud will live for
* Type: The type of gas to spawn (See chemical types above)
* Vertical Spread: The vertical radius of the gas cloud (OPTIONAL, default is 2)
* Thickness: Multiplier to apply to the thickness of the cloud (Eg. lower is more sparse) (OPTIONAL, default is 1)

Example:
```sqf
[
    getPos player, //Spawn at the players location
    5, //10 meters wide
    30, //30 seconds of lifetime
    0, //Spawn CS gas
    1.5, //Make the cloud 3m tall
    0.1 //Make the cloud sparse
] call CBRN_fnc_spawnMist;
```