###Function: LR_fnc_AddCreatorAction ###

This function adds a custom action to the mission maker. This allows adding custom scripting extensions which can be called at any point during the live mission.
While this may not seem obviously useful for most of you this new system allows more ambitious (and more scripted) missions in the future, where the creator can dynamically interact with the mission.

###Description:###
	Adds an action for the mission creator that allows executing code/functions
	during the live mission.

###Syntax:###

```
#!sqf

[_title, _name, _statement, _args] call LR_fnc_AddCreatorAction
```

### Parameters: ###

```
#!sqf

_title - The globally unique identifier of the action
_name - The name of the action as shown to players
_statement - The code executed upon calling the action, the following params are available: [_target, 
_caller, _args]
_args - Arguments for the statement script
```


### Return Values: ###
None

### Examples: ###

```
#!sqf

	[
		"MissionStart",
		"Start Mission",
		{hint "Mission started!";},
		[]
	] call LR_fnc_AddCreatorAction;

```

**Author: Mokka**