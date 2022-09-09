Here is a collection of useful guides, compositions, loadouts, scripts and everything else mission makers might find interesting.
If you have any questions the best place to ask is in the mission-maker channel on discord, if you don't have access and would like to make a mission for the unit just ask! We are all happy to help you get going.


## Mission Making Handbook
The Mission Making Handbook is a great resource for aspiring mission makers and as a final checklist to make sure you haven't missed anything when designing your OP.

**[Scarlet Pigs Mission Making Handbook](http://madletter.net/arma/Scarlet_Pigs_Mission_Making_and_QA_Handbook_v1.0.1.pdf)**

Some things regarding QA and loadouts might be slightly outdated.

[Mission Maker Checklist](https://docs.google.com/spreadsheets/d/15cjUwE39minSKfE1usNcS9tOhGQkoM_mnGqWnqaJSWo)


## Modpack
The current recommended modpack for mission makers can be found here:

[Mission maker modpack](https://github.com/MacbainSP/Scarlet-Pigs-Server-Stuff/blob/main/Modlists/ScarletPigs_MM_220827.html)

## Recommended loadouts
These are mostly similar the handbook above but with minor tweaks. Still, read through the guide for how to think when tweaking the loadouts.

Smoke color: purple for mass cas, red to mark enemy positions, white for
general usage

#### Basic medical kit (Everyone)
```
10-12 Bandages (Basic)
4-6 Bandages (Packing)
1 Epinephrine
1 Painkillers
2 Splints
2-4 Tourniquets
0-1 250ml saline/blood
```
#### Other basic gear (Everyone)
```
Radio: AN/PRC 152 (BLUFOR) / FADAK (REDFOR) / AN/PRC 148 (GREFOR)
Entrenching Tool
1-2 Grenades
2-3 Smokes
Spray Paint (Red) used to mark cleared buildings
7+ Magazines or 1000 Rounds for automatic riflemen (depending on caliber, 7.62 and higher
weigh too much to fit that much ammo)
```

#### Leadership kit
```
Long range radio
Map Tools
Vector 21 (Vector 21 Nite if parts of the mission take place at night)
MicroDAGR GPS
Also consider adding additional smoke
```

#### Combat Medic kit (in addition to [basic medical kit](#basic-medical-kit-everyone))
This loadout is designed for a solo medic in a squad, if you have several medics feel free to remove stuff.

If you have a platoon medic consider giving that one more supply and advanced equipment compared to the rest.
```
0-1 AED
0-4 Fast IO
6+ 16g IV needle
50+ Bandages (Elastic)
10+ Bandages (Basic) (resupply for riflemen)
20+ Bandages (Packing)
8+ Blood IV (1000ml) (can replace some with 500ml bags)
8+ Epinephrine
8+ Morphine
8+ Splints
8-12 Tourniquets
1 Surgical Kit (this goes into the vest)
```

#### Combat Engineer
```
0-1 Mine Detector
Wirecutter
Toolkit
```

#### Demo Specialist kit
```
Defusal kit
M152 or M57 Firing Device
0-1 Mine Detector
Wirecutter
2+ M112 demolition blocks (single or 4x)
```

## Scripts and snippets
Here are some useful scripts or snippets that you might want to use in your mission

### PBO Manager
The PBO manager can be used to open PBO files so you can edit them or see how things are done.
[PBO Manager](https://github.com/winseros/pboman3)

***

### Official Bohemia Interactive Wiki
The Official Bohemia Interactive Wiki contains all the available scripting commands and useful info on how to use them.
[Bohemia Interactive Wiki](https://community.bistudio.com/wiki/Category:Arma_3:_Editing)

***

### TFAR - Restore radio channels after respawn
Simply add the 2 scripts below.
<details>
  <summary>onPlayerKilled.sqf</summary>

```sqf
//default onPlayerKilled params, not needed for TFAR specifically.
params ["_player", "_killer"];

//check if we have short wave radio equipped, if so get the current settings.
if (call TFAR_fnc_haveSWRadio) then 
{
    private _swSettings = (call TFAR_fnc_activeSwRadio) call TFAR_fnc_getSwSettings;
    localNamespace setVariable ["tfar_sw_settings", _swSettings]; 
}
else 
{
    localNamespace setVariable ["tfar_sw_settings", nil];
};

//check if we have long range radio equipped, if so get the current settings.
if (call TFAR_fnc_haveLRRadio) then 
{
    private _lrSettings = (call TFAR_fnc_activeLrRadio) call TFAR_fnc_getLrSettings;
    localNamespace setVariable ["tfar_lr_settings", _lrSettings]; 
}
else 
{
    localNamespace setVariable ["tfar_lr_settings", nil];
};
```
</details>

<details>
  <summary>onPlayerRespawn.sqf</summary>

```sqf
//default onPlayerRespawn params, only _newUnit needed for TFAR specifically.
params ["_newUnit", "_oldUnit", "_respawn", "_respawnDelay"];

["save_tfar_settings", "OnRadiosReceived", 
{

    private _swSettings = localNamespace getVariable ["tfar_sw_settings", -1];
    if (typeName _swSettings == "ARRAY") then 
    {
        [(call TFAR_fnc_activeSwRadio), _swSettings] call TFAR_fnc_setSwSettings;
    };

    private _lrSettings = localNamespace getVariable ["tfar_lr_settings", -1];
    if (typeName _lrSettings == "ARRAY") then 
    {
        [(call TFAR_fnc_activeLrRadio), _lrSettings] call TFAR_fnc_setLrSettings;
    };
    
},
_newUnit] call TFAR_fnc_addEventHandler;
```
</details>

***

### Resupply Script
A small script to help handle resupply for when it is controlled by players.

[Instructions and download link](https://docs.google.com/document/d/1tj0p2Fa1FmIzTCCcbb0EwKMRtWLleTzpBWLAgNwSg2k)

***

### Name a Modpack
To give a modpack you make a preset name add this to the .htmlnext to the other meta tags.
```html
<meta name="arma:PresetName" content="preset name" />
```

### Various scripts
[A github with various scripts](https://github.com/specop0/arma_scripts)
```diff
- Is this useful?
```

***

```diff
- Anything from Compositions we can cut?
```
## Compositions
[Premade Loadouts](https://docs.google.com/spreadsheets/d/1wxcHPK7jVG2F73Z3j5XtEGx6GHoC0pOswD8sOj9GGEA)

[Scarlet Pigs' ARMA 3 Kit Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=2390153719)

[ScarletPigs_OPFOR_Militia](https://steamcommunity.com/sharedfiles/filedetails/?id=2362202278)

[ScarletPigs_MX-Kit](https://steamcommunity.com/sharedfiles/filedetails/?id=2332138171)

[ScarletPigs_OPFOR_TAF](https://steamcommunity.com/sharedfiles/filedetails/?id=2442501431)

[ScarletPigs_OPFOR_IAF](https://steamcommunity.com/sharedfiles/filedetails/?id=2445234242)

[ScarletPigs_OPFOR_IAF_Para](https://steamcommunity.com/sharedfiles/filedetails/?id=2445367969)

[ScarletPigs_OPFOR_Knockoff_PLA](https://steamcommunity.com/sharedfiles/filedetails/?id=2447720390)

[ScarletPigs_OPFOR_Knockoff_PLA_SOF](https://steamcommunity.com/sharedfiles/filedetails/?id=2448331142)

## Other resources
Stuff that don't fit in the other categories.
```diff
- Anything from Other resources we can cut?
```
[Arma Ordinance Specs](https://docs.google.com/spreadsheets/d/1q7i3OQS3EJPadF5s4gm_EQ3B2q5lYLKrc5ewFbu9SQ4)

[Arma3 Scripts for Triggers](https://docs.google.com/document/d/1p8zNYG69UswdpHv-koBkOboYzB6Twe1e6UgeLC4OZDg)

[Arma Scripts and Tricks Collection](https://docs.google.com/document/d/13aXmFJuR7T4Hk_NlQYTa-lREAirVP_kcSvgl2lYH8AU)

[Unit Organization & Equipment](https://www.battleorder.org/military-organization)

[Zeus Mission Generator](http://zeusmissiongen.com/#)






