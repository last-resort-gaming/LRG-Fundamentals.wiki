# LR_fnc_ConfigZeus
**Author: MitchJC**

## Description:
This Function is automatically called by a Game Master Module if it has the "_LRG Fundamentals: Config Zeus_" checkbox enabled. This only applies to that Zeus. It can also be called manually using the Syntax below, although this is for backwards compatibility only. Mission makers should only use the checkbox from now on.

This function provides the following functionality:

* Sets the difficulty settings of any Zeus placed AI to those defined in LRG AI
* Enables [Dynamic Simulation](https://community.bistudio.com/wiki/enableDynamicSimulation) on Zeus placed objects - The [Dynamic Simulation System](https://community.bistudio.com/wiki/enableDynamicSimulationSystem) must be enabled in Attributes - Performance for this have an effect.


## Syntax:


`[_object] call LR_fnc_ConfigZeus;`



## Parameters:

_object - Zeus Module to apply the function to.  <OBJECT>

## Examples:


`Example 1:	[this] call LR_fnc_ConfigZeus;`

![Config Zeus](https://i.ibb.co/c8z7R3b/image.png)