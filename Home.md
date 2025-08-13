# HOTKEY PARALLELS WIKI

Welcome in the wiki!

## Basics
The top bar of icons contains every actions possibles, the scroll area contains the columns of actions and hotkey details for each imported file and the bottom bar uses Maya's help line to display description of UI element hovered by the cursor.

<img width="960" height="585" alt="In-use window example" src="https://github.com/user-attachments/assets/1bb54c7d-613a-4a1f-8239-6defb559b23f" />

***

Each hotkey for each file is compared to it's equivalent on the main file, the first file column from left to right.
Actions on the left column display the action name and, if there is one, action runtime command.
Hotkeys display their comparaison state, shortcut and onPress/onRelease/repeatable/custom script infos.

Hotkeys compared to the main file can be:
* Identical
* Different
* Added (unexistant on the main file)
* Missing (unexistant unlike on the main file)
* Non existant/None (unexistant on the file and on the main file)
* Removed

Removed hotkeys: Maya registers unassigned default keys including when the key is directly used for another action. Those actions should show on the last rows and be nammed 'HKP_Removed_()' with between parenthesis the shortcut. They can be hidden or displayed at anypoint with the crossed eye button.

***

Hotkey file columns can be reordered via dragging the file name over the left/right arrows or referencing the index and clicking on the buttons:

![HKP_02_SetOrder](https://github.com/user-attachments/assets/3d276403-3076-4bc3-9735-c916dff75c08)

***

Four themes are accessible for comfort of use: Very dark, dark, gray, light
<img width="960" height="585" alt="Window themes preview" src="https://github.com/user-attachments/assets/7cd2822a-cdea-4411-a889-4cb2bbd5e78c" />

***

## Issues
⚠️ If an error occured for some reason during a file import, the progress window will be stuck loading. But there can only be one window of the kind on Maya so it needs to be properly closed via the second top right button of Hotkey Parallels window and 'Force stop'.
<img width="960" height="585" alt="Force stop process" src="https://github.com/user-attachments/assets/19b34053-de2a-42e8-aadd-e38d84a087e4" />