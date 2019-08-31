# Users
There are two basic types of protective gear. Protective masks (Promask / Gas Mask) and Suits (MOPP / CBRN). Note that some variants of these may come with hoods. This will be reflected by the actual model. If you can see the neck, it does not have a hood.  
When wearing a mask, there will be a obstructive overlay placed on screen.  

***

# Mission Makers / Mod Makers
Protective gear is defined in the config files, as such it is not possible to define new gear in a mission file.
All masks are defined in cfgGoggles and all suits are defined in cfgWeapons.
The levels of protection a piece of gear offers are based on the `CBRN_protectionLevel` value which is a flag byte with the following values:  
```
1 - Covers mouth/eyes (Ie protects against CS gas)
2 - Has filter (Ie protects against Asphyxiants)
4 - Has hood
8 - Covers body
```
Example values:
```
CBRN_protectionLevel = 1 + 2; //Most gasmasks
CBRN_protectionLevel = 4 + 8; //A suit with a hood
CBRN_protectionLevel = 1 + 2 + 4 + 8; //Protects everything
```

To determine the level of protection a unit currently has, use the `CBRN_fnc_getProtectionLevel` function (Note the unit does NOT have to be local). This will return a number from -1 to 2 with the following values:
```
-1 : Unit has no protection
 0 : Unit is protected against CS gas
 1 : Unit is protected against asphyxiants
 2 : Unit is protected against nerve agent
```
Example:
```sqf
player call CBRN_fnc_getProtectionLevel
```
You can also detect when a units protection level changes by listening for the local CBA event `CBRN_unitProtectionLevelChanged`:
```sqf
["CBRN_unitProtectionLevelChanged", {
    params ["_unit", "_protectionLevel"];

    //Your code here
}] call CBA_fnc_addEventHandler;
```