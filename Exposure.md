# Users
All gases cause similar effects on units. The only appreciable difference is the speed/permanence of the effects.
When actively exposed, units will experience blurred vision, coughing, and AI will experience a significant drop in skill.
After exposure these will persist (Except for CS Gas). The severity of these effects will depend on the amount of exposure the unit experiences (Ie. Short exposure means less severe side effects).
Additional effects such as limping, unconsciousness, and death may occur with enough exposure (The thresholds for all effects may be modified via CBA settings).

***

# Mission Makers
The amount of exposure a unit has experienced may be found in the units `CBRN_exposure` variable. Note that this variable is local only (Ie. it must be set/read on the machine the unit is local to). It is a number starting at 0 that is incremented for every second a unit is actively exposed. Note that to let the system know this variable has changed you must raise the local CBA event `CBRN_unitExposureLevelChanged` with the parameters `_unit` and `_newExposure`.
```sqf
player getVariable ["CBRN_exposure", 0];
player setVariable ["CBRN_exposure", 10];
["CBRN_unitExposureLevelChanged", [player, 10]] call CBA_fnc_localEvent;
```
You may also check `CBRN_isCurrentlyExposed` to check if a unit is actively being exposed (This is also true when inside CS Gas). This variable should not be modified