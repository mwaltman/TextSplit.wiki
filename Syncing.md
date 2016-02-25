# Syncing

Importing from txt files will convert the txt file into a tst file and create a copy. That is, after the tst file is created, any edit to the tst or the txt files will not show up in the other. The same is also true when exporting to a txt file: the tst file is converted into a txt file and a copy is created.

If edits to either files must show up in the other file, then syncing should be used. If syncing is enabled, then both files can be synced easily by using the Sync controls on the navigation window.

### How to use syncing

First go to `Edit | Sync Settings...`, then enable 'Sync with txt file' and configure the sync settings. See [Sync settings](https://github.com/mwaltman/TextSplit/wiki/Settings:-Syncing) for more information.

After syncing is enabled, the Sync controls on the navigation window will also enabled. From here you have access to two buttons. **Sync tst** on the left will overwrite the contents of the tst file with that of the synced txt file. **Sync txt** on the right, on the other hand, will overwrite the contents of the synced txt file with that of the tst file. Note that overwriting cannot be undone, so in both cases a message box will pop up asking whether you really want to overwrite the file.

### Automatic syncing

If syncing is enabled, TextSplit will automatically attempt to sync both files on multiple occasions.

- When the tst file is opened, a message box will pop up asking whether to immediately sync the tst file.
- When the tst file is saved, a message box will pop up asking whether to also sync the txt file. A message box will not appear and syncing will be done automatically if 'Auto sync txt on save' is checked in sync settings.

### Txt file location error

If syncing is enabled and the tst file is opened, TextSplit will first check whether the synced txt file still exists at the path that is given in the sync settings. If this is not the case, then a 'Txt file location error' dialog will pop up and syncing will automatically be disabled.