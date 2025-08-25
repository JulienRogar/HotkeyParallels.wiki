# 1.0.1
(2025/08/13)
### Changes:
* UI partially reworked to allow window dynamic resizing (movable borders) !!\
-It should be as big as you want and minimum size as with one file with one action.\
-Some cases won't require anymore to rebuild the action and file columns.
* Window size also won't be as influenced by the number of file and action, only when it makes scrollbar(s) appear.
* Refresh confirmation upgrade:\
-`Remove file`, `Set as reference file` and `Move file column` buttons will now ask before doing cumulative actions when a refresh confirmation is already ongoing.\
-`Import file(s)`, `Clear all files` and setting a theme will directly confirm the refresh.
* Setting a theme should keep the value of the file index field and it's lock toggle's state.

### Small changes:
* Removal of os module import left my mistake.
* Window settings for progress window now uses action column's background color on non-Dark themes to be more visible.
* Removal of small unused code.
* More consistant backgroundColor/parent code order for multiple controls.
* Small optimization for file count checks.

### Fixes:
* Setting a theme will now update the file index field's max value to match current number of files.

### Notes:
1.0.1b:\
-Removed unused variable and updated version on window's title.\
1.0.1c:\
-Added info when hovering a file name text, including the file name and the column index.

# 1.0.0
(2025/08/09)\
\
-Release!