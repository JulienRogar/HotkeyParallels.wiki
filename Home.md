# HOTKEY PARALLELS WIKI

Welcome in the wiki!

## Basics
### Interface
The top bar of icons contains every actions possible. The scroll area contains the columns of actions, each imported file(s) with their details for hotkeys on each action row. And the bottom bar uses Maya's help line to display custom descriptions of UI elements hovered by the cursor.

<img width="960" height="585" alt="In-use window example" src="https://github.com/user-attachments/assets/c7e7b14d-5eda-40f2-a9f5-6821446c76e3" />

***

### Hotkey comparison states
Each hotkey for each file is compared to it's equivalent on the main file, the first file column from left to right.
Actions on the very left column display the action name and under, if there is one, the action runtime command.
Hotkeys display their comparaison state, complete shortcut and onPress/onRelease/repeatable/custom script infos.

Hotkeys compared to the main file can be:
* Identical
* Different -- different hotkey infos than on main file
* Added -- unexistant on the main file but existant on the file of the column
* Missing -- unexistant on the file of the column unlike on the main file
* Non existant/None -- unexistant on both the file of the column and the main file
* Removed (see right under)

Removed hotkeys: Maya registers unassigned default keys including when the key is directly used for another action. Those actions should be ordered on the last rows and be nammed 'HKP_Removed_()' with between parenthesis their shortcut. They can be hidden or displayed at anypoint with the crossed eye button.

***

### File column actions
An action can be done on a file by dragging the file name over the four next buttons or referencing it's index on the file index field and clicking on the buttons.

**-Remove file**\
Remove the aimed file.

**-Set as reference file**\
Insert the aimed file as the first file, every other files will be compared to it.

**-Reordering (left/right)**\
Reorder one file column to the left or right. A file moved to the first index will become the main file.\
The small lock toggle on top right of the file index field allows to keep track of a file's index when it gets moved.

![HKP_02_SetOrder](https://github.com/user-attachments/assets/3d276403-3076-4bc3-9735-c916dff75c08)


***

### Interface themes
Four themes are accessible for comfort of use: Very dark, dark, gray and light. You can set the theme via the top right gear button.

<img width="960" height="585" alt="Window themes preview" src="https://github.com/user-attachments/assets/7cd2822a-cdea-4411-a889-4cb2bbd5e78c" />

***

## Issues
⚠️ If an error occured for some reason during a file import, the progress window will be stuck loading. But there can only be one window of the kind on Maya so it needs to be properly closed via the second top right button of Hotkey Parallels window and 'Force stop'.

<img width="960" height="585" alt="Force stop process for progress window" src="https://github.com/user-attachments/assets/19b34053-de2a-42e8-aadd-e38d84a087e4" />

***

Every suggestion or issue report is greatly welcomed, hopefully this tool can be useful to you