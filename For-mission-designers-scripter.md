As a mission designer/scripter you have the ability to create global markers in the 3DEN editor.  
These created markers aren't editable by default for any player ingame.

### Keybinds
To make our live easier, we hardcoded the keybinds in 3DEN. The keybinds are the default CBA keybinds listed [here](https://github.com/Metis-Team/mts_marker/wiki/For-users#cba-keybinding).

### Functions
We provide a number of public functions for using our markers.  
For more information about the function itself and its parameters, you can read more about it in the header of every function.

| Function                                                                                                                                            | Description                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [mts_markers_fnc_createMarker](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_createMarker.sqf)                 | Create marker with given channel locality.                |
| [mts_markers_fnc_createMarkerLocal](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_createMarkerLocal.sqf)       | Create marker only on the clients machine.                |
| [mts_marker_fnc_deleteMarker](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_deleteMarker.sqf)                  | Delete marker.                                            |
| [mts_markers_fnc_generateUniquePrefix](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_generateUniquePrefix.sqf) | Generates unique marker prefix name.                      |
| [mts_markers_fnc_setMarkerPos](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_setMarkerPos.sqf)                 | Broadcast new marker pos to channel of the origin.        |
| [mts_markers_fnc_setMarkerPosLocal](https://github.com/Metis-Team/mts_marker/blob/release/addons/markers/functions/fnc_setMarkerPosLocal.sqf)       | Sets the new marker position only on the clients machine. |

### Icon, Modifier and Echolon lists
For functions like createMarker, IDs are needed for the modifier or echelon parameter. Those IDs can be retrieved from the following lists: 

| ID | Icons                          |
|----|--------------------------------|
| 0  | Empty (No marker)              |
| 1  | Infantry                       |
| 2  | Infantry Mechanized            |
| 3  | Infantry Motorized             |
| 4  | Armor                          |
| 5  | Anti Armor                     |
| 6  | Anti Armor Armored             |
| 7  | Anti Armor Motorized           |
| 8  | Maintenance                    |
| 9  | Air Defence                    |
| 10 | Air Defense Missile            |
| 11 | Fixed Wing                     |
| 12 | Rotary Wing                    |
| 13 | Unmanned systems               |
| 14 | Engineer                       |
| 15 | Armored Engineer               |
| 16 | Motorized Engineer             |
| 17 | Field Artillery                |
| 18 | Self-Propelled Field Artillery |
| 19 | Mortar                         |
| 20 | Tracked Mortar                 |
| 21 | Reconnaissance                 |
| 22 | Reconnaissance Armored         |
| 23 | Reconnaissance Motorized       |
| 24 | Surface-Surface Missile        |
| 25 | CBRN                           |
| 26 | Military Intelligence          |
| 27 | Military Police                |
| 28 | Signal Unit                    |
| 29 | Combat Service Support         |
| 30 | Medical                        |
| 31 | Supply                         |
| 32 | Transportation                 |
***
| ID | Modifier 1               |
|----|--------------------------|
| 0  | Empty (No marker)        |
| 1  | Air assault              |
| 2  | Attack                   |
| 3  | Maintenance              |
| 4  | Multiple Rocket Launcher |
| 5  | Single Rocket Launcher   |
| 6  | Sniper                   |
***
| ID | Modifier 2        |
|----|-------------------|
| 0  | Empty (No marker) |
| 1  | Airborne          |
| 2  | Heavy             |
| 3  | Medium            |
| 4  | Light             |
| 5  | Mountain          |
| 6  | VSTOL             |
| 7  | Wheeled           |
***
| ID | Group size/Echelon|
|----|-------------------|
| 0  | Empty (No marker) |
| 1  | Team/Crew         |
| 2  | Squad             |
| 3  | Section           |
| 4  | Platoon           |
| 5  | Company/Battery   |
| 6  | Battalion         |
| 7  | Regiment/Group    |
| 8  | Brigade           |
| 9  | Division          |
| 10 | Corps             |
| 11 | Army              |
| 12 | Army Group        |
