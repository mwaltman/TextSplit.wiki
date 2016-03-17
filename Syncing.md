# Syncing

Importing from txt files will convert the txt file into a tst file and create a copy. That is, after the tst file is created, any edit to the tst or the txt files will not show up in the other. The same is also true when exporting to a txt file: the tst file is converted into a txt file and a copy is created.

If edits to either files must show up in the other file, then syncing should be used. If syncing is enabled, then both files can be synced easily by using the sync controls on the [navigation window](https://github.com/mwaltman/TextSplit/wiki/Navigation-window).

### How to use syncing

First go to `Edit | Sync Settings...`, then enable '*Sync with txt file*' and configure the sync settings. See [Sync settings](https://github.com/mwaltman/TextSplit/wiki/Settings:-Syncing) for more information.

After syncing is enabled, the sync controls on the navigation window will also be enabled. From here you have access to two buttons. **Sync tst** (on the right) will overwrite the contents of the tst file with that of the synced txt file. **Sync txt** (on the left), on the other hand, will overwrite the contents of the synced txt file with that of the tst file. 

If syncing is enabled, then the txt file can be synced automatically when saving. This can be done by enabling '*Auto sync txt on save*' in sync settings.

Note that overwriting cannot be undone, so when syncing the txt file a message box will pop up asking whether you really want to overwrite the file. This message box can be suppressed by enabling the '*Disable overwrite dialog when syncing txt file*' setting in sync settings. It is advised to only enable this setting if you know that you can safely alter the txt file.