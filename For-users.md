Our PR Manager wouldn't write the wiki page for us, so we need to do it ourselves.  

Hint: You also can create markers in the briefing.

### Requirements
You need the latest version of [CBA_A3](https://github.com/CBATeam/CBA_A3/releases).  

### CBA Keybinding
We use CBA Keybindings (more infos about it [here](https://github.com/CBATeam/CBA_A3/wiki/Keybinding)).  
**Beware that the 3DEN editor uses the default keybinds even if you changed them in CBA!**  
Default keybinds:  

| Action        | Key                     |
|---------------|-------------------------|
| Create marker | SHIFT + LMB             |
| Delete marker | DELETE                  |
| Move marker   | ALT + LMB (Drag&Drop)   |
| Edit marker   | SHIFT + E               |

### Behavior
We tried to maintain the ArmA vanilla behavior of markers but also changed it a bit to suit our standard of realism. In the following text we want to clarify our change in behavior.  

If you **create** a marker it will be distributed through the channel you selected. If you're intrested who will get the marker, you can find more about it [here](For-mission-designers#broadcast-channel).  

The **moving or deletion** of a marker will be updated based on the channel the marker was created. That means if you create a marker in the group channel and then move or delete it, every player in your group will get the update.  
Now, if someone in your group leaves the group then he will still see the marker but won't get updates anymore which means the marker will stay even if you move or delete it, the same principal applies to the player who left the group. You could say that the one marker duplicated and both became independent.  
If the player who left joins the group again, he will get updates on the marker again provided that the marker still exists for both players.  
That behavior differs from ArmA vanilla. In ArmA vanilla deleting a marker results in a global deletion.

If you **edit** a marker it will behave the same as deleting and then creating a new marker on the same position.  

### Disclaimer
Our mod only provides the ability to create military symbols.  
We do **not** verify the correctness of given combinations of icon and modifiers.
For correct military symbols please refer to the *APP-6(C)* regulation.

Following modifier restriction apply to:

| Modifier                 | Remarks                                                                        |
|--------------------------|--------------------------------------------------------------------------------|
| Attack                   | Normally used with aviation.                                                   |
| Single Rocket Launcher   | Must be used in conjunction with the field artillery icon.                     |
| Multiple Rocket Launcher | Must be used in conjunction with the field artillery icon.                     |
| VSTOL                    | Normally used in conjunction with fixed wing aviation or rotary wing aviation. |

