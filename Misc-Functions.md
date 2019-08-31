These functions exist to help mission makers / mod makers to interface with the mod:

### CBRN_fnc_isAreaContaminated
```
DESCRIPTION:
	This function will check if the given position is contaminated
	
PARAMETERS:
	Position
		The position to check
		
RETURNS
	Array
		Type 1
			Bool showing the area is contaminated with a type 1 chemical
		Type 2
			Bool showing the area is contaminated with a type 2 chemical
		Type 3
			Bool showing the area is contaminated with a type 3 chemical
	
EXAMPLE
	(getPos player) call CBRN_fnc_isAreaContaminated
```

***

### CBRN_fnc_makeImmune
```
DESCRIPTION:
	This function will make the given unit immune to chemical weapons
	This function has a global effect
	The given unit does NOT have to be local
		
PARAMETERS:
	Unit
		The unit to make immune
		
		Immune
		True/False should the unit be immune
			
RETURNS
	Nothing
		
EXAMPLE
	[player, true] call CBRN_fnc_makeImmune;
```

***
### CBRN_fnc_assignCoughIdentity
```
DESCRIPTION:
	This function will assign a cough identity to the given unit
	This function has a global effect
	This function is called automatically by CBA XEH
		
PARAMETERS:
	Unit
		The unit to assign the cough identity to
			
	Cough Identity (OPTIONAL)
		The identity to assign to to the unit, if non is provided, one is chosen at random
			
RETURNS
	Nothing
	
EXAMPLE
	[player, "assaultboy"] call CBRN_fnc_assignCoughIdentity
```

***
### CBRN_fnc_hasMaskInInventory
```
DESCRIPTION:
	This function will check if the given unit has a mask in their inventory that can protect against level 1 gas
		
PARAMETERS:
	Unit
		The unit to check
			
RETURNS
	Nothing
		
EXAMPLE
	_unit call CBRN_fnc_hasMaskInInventory
```