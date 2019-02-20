# LR_fnc_initInspectableIntel
Author: Mokka & MitchJC

## Description:
Initializes a given object as a piece of inspectable intel.
Upon interaction, the player that started interaction will have
the piece of intel as a full-screen image with the ability to 
display supplied text (optionally).
Players can also take the intel, adding the acquired intel
to the diary (on the map) of all players.

## Syntax:
`[_object , _texture , _diaryPicture , _diaryRecord , _fullScreenText , _actionTitle , _sharedWith, _notifySide] call LR_fnc_initInspectableIntel;`

## Parameters:
_object - The object to initialize
_texture - The path to the texture of the intel which shall be displayed in full-screen upon inspection
_diaryPicture - The path to the picture which shall be displayed in the diary
_diaryRecord - Array containing the message in format: [Title, Entry Text]
_fullScreenText - Optional: The text to be shown if player clicks button "Read" during inspection
_actionTitle - Title of the action to be added to the object for picking up
_sharedWith - The side with which the intel shall be shared (default: west)
_notifySide - Optional: Notify the player's side through systemChat? (default: no)

## Examples:

`		[`
		`this,`
		`[`
			 `"data\images\example.paa"`
			`,"data\images\example_small.paa"`
			`,[`
				 `"Intel Report Nr 332-Charlie"`
				`,"Lorem Ipsum dolor sit amet, etc etc"`
			`]`
			`,"Lorem Ipsum"`
			`,"Search Files"`
			`,west`
			`,true`
		`]`
	`] call LR_fnc_initInspectableIntel;`
