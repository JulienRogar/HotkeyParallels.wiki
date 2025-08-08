# HOTKEY PARALLELS WIKI

Welcome in the wiki!

## Basics
The top bar of icons contains every actions possibles, the scroll area contains the columns of actions and hotkey details for each imported file and the bottom bar uses Maya's help line to display description of UI element hovered by the cursor.

<img width="960" height="585" alt="In-use window example" src="https://github.com/user-attachments/assets/f6c3b020-d6bd-41bf-ae35-430d6407d347" />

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

![HKP_02_SetOrder](https://github.com/user-attachments/assets/3c5452fc-fc67-4c69-a400-15073919ac7b)

***

Four themes are accessible for comfort of use: Very dark, dark, gray, light
<img width="1280" height="780" alt="Window themes preview" src="https://github.com/user-attachments/assets/8b137776-ba89-4ff8-9baf-1d5805aa14f6" />

## Issues
⚠️ If an error occured for some reason during a file import, the progress window will be stuck loading. But there can only be one window of the kind on Maya so it needs to be properly closed via the second top right button of Hotkey Parallels window and 'Force stop'