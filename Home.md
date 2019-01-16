[h1]Important Update Info![/h1]
We're pleased to announce the latest version of LRG Fundamentals. In Version 1.3.5 we have move various settings to the CBA Settings system (Settings - Addon Options in the editior.)
Therefore the following modules are no longer required:

AI Difficulty Settings
Channels
Mission Setup

These settings are now defined in CBA Settings, you can go ahead and delete these modules. If you already have these modules placed, don't worry, this update won't break your game - just be aware the settings you put in the module will not be used.

Long story short, remove the modules named above and use Addon Options instead!

The Spawn AI and Safe Zone modules are unaffectied in this update.

If you're unsure what to do or have an concerns or issues with these changes, let us know in the comments, exciting times ahead!

[h1]What is LRG Fundamentals?[/h1]
[url=https://www.lastresortgaming.net/]Last Resort Gaming[/url]
[url=Discord.LastResortGaming.net]Discord[/url]

LRG Fundamentals is a modular Functions and Media library, created to make mission making quick and easy! A mod created by the Last Resort Gaming community for everyone to use, this mod is designed to work either on it's own or with any other mod you wish to use. The development team has worked on various Arma 3 projects over the last 4 years and we're keen to pass on our work. LRG Fundamentals has been privately used for the best part of 2 years but now it's time we share all that we've achieved. This is a tried and tested system but we've still got work to do to add even more!

LRG Fundamentals is entirely open source and our source files can be downloaded [url=https://bitbucket.org/MitchJC/lrg-fundamentals/downloads/]here[/url]You're welcome to view the files and create your own changes.

LRG Fundamentals can create your mission all within the Eden editor. Using the LRG Modules you can create a complete mission with huge amounts of variation, all without any additional mission files!

Not only that, we provide [b][url=https://bitbucket.org/lastresortgaming/lrg-template/downloads/]Template Missions[/url][/b] that you can use to see how much functionality is available. Using the templates you can easily create a mission in under 10 minutes and have the full setup that would usually take hours!

LRG Fundamentals is designed to work either with just CBA or with other mods. It's functions will change depending on what other mods are selected. e.g. If ACE is enabled it will use the ACE Interaction Menu. If ACE is disabled it will use vanilla scripts. This mod is best used with ACE and TFAR for full functionality but still works without.

[h1] Key Features [/h1]
[list]
[*]Configure your entire mission using CBA Settings in the Editior!
[*]Spawn multiple customisable AI Obectives by placing AI Spawn Modules on each location.
[*]Create multiple safezones by placing Safe Zone Modules where you need them.
[*]Customise Chat Channels and Duration using the Channel settings
[*]Intergrated @ACE Cue Cards and writable notepad.
[*]Custom respawn on start template. 
[*]Preset Arsenals and Ammobox (ACE compatible) Functions
[*]Various IED/Explosive functions
[*]Player Configuration - Sets traits, loadouts and TFAR frequencies (When TFAR enabled)
[*]Zeus Configuration - Sets AI skill level on placement and Dynamic Simulation.
[*]Intel/AddAction functions for easy to make Objectives!
[*]In game Cue Cards and Notepad
[*] Various IED and explosives Functions
[*]Pilot Restrictions
[*]Dynamic Weather
[*] Side chat restrictions
[*] Casualty Simulation (Training)
[*]Pop Up Target resetting (Training)[/list]
and many many more!

We also include the following open source  external functions, modified to work with LRG Fundamentals:
[list]
[*]AIS Revive (When ACE not available)
[*]CHVD View Distance
[*] Use of DERP Occupy functions
[*] Use of YAINA Crewnames and FPS counter Functions
[/list]

[h1] What else does LRG Fundamentals do?[/h1]
The modules is only a part of what LRG Fundamentals can do. This mod also includes a library of functions that you can call from the editor. These functions can do things from setting players default radio frequencies by group to simulating air crashes. To see the growing list of Functions, check out the [url=https://bitbucket.org/MitchJC/lrg-fundamentals/wiki/browse/]Functions Library[/url] for a guide on how to use them.

Example 1;
[_object, _title, _time, _sound] call LR_fnc_LaptopHoldActions;
Example 2:
[_vehicle, _detonationRadius, _proximityRadius, _secondaries, _announce, _announceInterval] call LR_fnc_IEDVehicle;

[h1]I have an issue, how do I report it?[/h1]
If you find something not working as expected, let us know by posting a briefing outline of the problem in the Issues post on this page. Alternatively join our [url=Discord.LastResortGaming.net]Discord[/url] page and message one of the development team.

[h1]I have a suggestion for a new feature, how do I submit this?[/h1]
Again, use the suggestions post on this page with a brief outline of what you'd like to see. We'll be sure to get back to you and let you know if it's possible. LRG Fundamentals was founded on the demand and supply principle. If our mission makers requested a function, we'd add it to the library. The idea is you can create a vast array of complex objectives just by calling 1 function in the init field of an object, copied from the library!

[h1]Will this mod create a dependency??[/h1]
This Mod will create a dependency if you use modules, such as the Spawn AI or Safe Zone module. However, this mod is designed to be used in a multiplayer environment and for best results should be on both server and client.

[h1]Can I get involved?[/h1]
If your thinking of getting involved, either playing Official LRG Missions or wanting to contribute to this mod, come speak to us on [url=Discord.LastResortGaming.net]Discord[/url].

[h1]Coming Soon[/h1]
[list]
[*]Spawn AI available from Zeus
[*] Player and Object attributes (checkboxes for traits, loadouts ect)
[*] [strike]Expansion of Map Icons customisation in CBA Settings[/strike] Released in v1.3.6
[*] Various Factions to be added to Spawn AI module
[/list]