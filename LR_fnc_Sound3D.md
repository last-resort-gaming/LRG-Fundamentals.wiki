###LR_fnc_Sound3D###
**Author: MitchJC**
###Description:###
Plays a sound from CfgSounds on an object in 3D space. Sound follows object if moving.
###Syntax:###
```
#!sqf
[_object, _SoundClass, _distance, _pitch] call LR_fnc_Sound3D;

```

###Parameters:###
```
#!sqf
_object - Object the Sound is played from.  <OBJECT>
_SoundClass - Class name of sound from CfgSounds <STRING>
_distance - How far away the sound can be heard from _object. <NUMBER>
_pitch - pitch of the sound. Should usually be 1. <NUMBER>

```

###Examples:###
```
#!sqf
Example 1:	[Speaker, "AirRaid", 500, 1] call LR_fnc_Sound3D;
Example 2:	[Jason, "JohnCena", 250] call LR_fnc_Sound3D;
Example 3:	[this, "NukeAlarm", 250] call LR_fnc_Sound3D;

```