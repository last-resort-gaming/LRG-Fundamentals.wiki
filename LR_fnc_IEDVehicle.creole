###LR_fnc_IEDVehicle###
**Author: Mokka**
###Description:###
Sets up a given vehicle as a driven IED. The explosive will be armed and primed for detonation if any player comes within the given radius.
The explosives will detonate roughly after the time given has passed.
The detonation may also produce smaller secondary detonations. If set to true, an announcement will be made to all players once the IED has been armed, indicating the approximate time until detonation and when it is about to detonate. Additionally, you can set the _announceInterval parameter to enable occasional announcements about the time left until detonation.

The armed IED vehicle can be disarmed through a mouse-wheel action.  Once disarmed it cannot be primed again.

If _announce is set to false there will be no announcements at all! The IED is silent from the moment it's armed up to the point of detonation, the only audiovisual feedback being the explosion.

###Syntax:###
```
#!sqf
[_vehicle, _detonationRadius, _proximityRadius, _secondaries, _announce, _announceInterval] call LR_fnc_IEDVehicle;

```

###Parameters:###
```
#!sqf
_vehicle - The vehicle which shall be initialized <OBJECT>
_detonationTime - The time in seconds after which the explosives will go off once armed <NUMBER>
_proximityRadius - The IED will be armed if any player comes closer to the vehicle than this radius (in metres) <NUMBER>
_secondaries - Enable the detonation of the IED to also produce a random amount of secondary explosions <BOOLEAN>
_announce - Set to true to enable announcements about the state of the IED <BOOLEAN>
_announceInterval - The interval in seconds in which players should be informed about the time left until detonation <NUMBER>
```

###Examples:###
```
#!sqf
Example 1:	[this, 120, 20, true, true, 30] call LR_fnc_IEDVehicle;

```