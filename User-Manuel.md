> [!TIP]
> You also can create markers in the briefing and 3DEN editor.

### Requirements
You need the latest version of [CBA_A3](https://github.com/CBATeam/CBA_A3/releases).  

### CBA Keybinding
We use CBA Keybindings ([click here](https://github.com/CBATeam/CBA_A3/wiki/Keybinding) for more info).  
Since [update 1.3.0](../releases/tag/v1.3.0.210531) you can change the keybinds for the 3DEN editor.  
**When assigning keybinds for the 3DEN editor, beware that not all non-standard keybinds are supported!**  

Default keybindings:  

| Action        | CBA Keybinding (changeable) | 3DEN Editor (changeable) |
|---------------|-----------------------------|--------------------------|
| Create marker | SHIFT + LMB                 | AltGr (since 1.2.1)      |
| Delete marker | DELETE                      | DELETE                   |
| Move marker   | ALT + LMB (Drag&Drop)       | ALT + LMB (Drag&Drop)    |
| Edit marker   | SHIFT + E                   | SHIFT + E                |
| Copy marker   | CTRL + C                    | SHIFT + C                |
| Paste marker  | CTRL + V                    | SHIFT + V                |

### CBA Settings
We also use CBA Setting ([click here](https://github.com/CBATeam/CBA_A3/wiki/CBA-Settings-System) for more info).  

**Options:**
- **Save Last Selection:**  
  - By default deactivated
  - Remembers the last created marker. On next creation all data from the previous marker is selected.
- <del>**Show Presets window by default:**</del> (removed since update 1.8.0)
  - By default deactivated
  - Opens Presets window when the marker interface is being opened.
- **Use Arma colors** ([update 1.4.0](../releases/tag/v1.4.0.220228))
  - By default deactivated
  - Use Arma colors instead of APP-6 colors.

### Presets
Since [update 1.2.0](../releases/tag/v1.2.0.181110) we added Presets. Presets allow you to save your assembled marker combination to the profile which means that they are even accessible after game restart.  
To **save** a preset simply assemble the marker you want to save and give it a name (you are allowed to use dublicate names).  
To **load** a preset, you can either select the preset and press the load button or double klick the selected preset.  
We even included a search bar for your comfort.

### Behavior
We tried to maintain the ArmA vanilla behavior of markers but also changed it a bit to suit our standard of realism. In the following text we want to clarify our change in behavior.  

If you **create** a marker it will be distributed through the channel you selected. If you're interested who can see the marker, you can find more about it [here](For-mission-designers#broadcast-channel).  

**Moving or deleting** a marker will be updated based on the channel the marker was created. That means if you create a marker in the group channel and then move or delete it, it will be updated for every player in that group.  
Now, if someone leaves your group then the group marker will not be updated for him anymore. The same applies the other way around. It's like the marker is being duplicated and both became independent.  
If that player joins the group again, he will get updates on the marker from that time on again but changes that were made while that player wasn't in the group are not being transferred.    
That behavior differs from ArmA vanilla. In ArmA vanilla deleting a marker in any channel results in a global deletion.

If you **edit** a marker it will behave the same as deleting and then creating a new marker on the same position.  

By **copying and pasting** a marker, a new marker will be created in the channel you're currently in. It's also possible to copy 3DEN/non-editable markers. The pasted marker will be editable.

### Disclaimer
Our mod only provides the ability to create military symbols.  
We do **not** verify the correctness of given combinations of icon and modifiers.
For correct military symbols please refer to the regulation *APP-6(E)*.

Following modifier restriction apply to:

| Modifier                 | Remarks                                                                        |
|--------------------------|--------------------------------------------------------------------------------|
| Attack                   | Normally used with aviation.                                                   |
| Single Rocket Launcher   | Must be used in conjunction with the field artillery icon.                     |
| Multiple Rocket Launcher | Must be used in conjunction with the field artillery icon.                     |
| VSTOL                    | Normally used in conjunction with fixed wing aviation or rotary wing aviation. |