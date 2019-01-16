###LR_fnc_CrashSite###
**Author: MitchJC & Mokka**
###Description:###
Simulates an aircraft being shot down. Players are knocked unconscious and awake near the crash location, basically like Lost.
###Syntax:###
```
#!sqf
[_stage, [_vehicle, _Crashsite, _players]] call LR_fnc_CrashSite;

```

###Parameters:###
```
#!sqf
_stage - Used to execute a specific part of this function. <STRING>
_vehicle - Variable name of aircraft to be 'crashed'.  <OBJECT>
_crashsite - Location of crash site. <OBJECT or ARRAY>
_players - Returns players in _vehicle. <ARRAY>
```

###Examples:###
```
#!sqf
Example 1:	["", [CrashPlane, getPos crashSite]] call LR_fnc_crashSite;
Example 2:	["", [MyPlane, [1234,4321,0]]] call LR_fnc_crashSite;

```