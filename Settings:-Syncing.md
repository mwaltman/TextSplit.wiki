# Sync settings

To edit the sync settings of the tst file that belongs to the currently focused display window, go to `Edit | Sync settings...`. You will see the edit sync settings dialog as shown below.

![Sync settings window](https://raw.github.com/mwaltman/TextSplit/master/Misc/Wiki/SyncSettingsWindow.png)

- *Sync with txt file*: enables or disables the sync functionality. Enabling this will also enable the fowwing controls:
 - *Txt file location*: the path to the txt file that the tst file will be synced with. Press **Browse...** to select a txt file.
 - *Slide delimiter*: the delimiter that is used to separate slides in the txt file. The delimiter can consist of multiple lines.
 - *Auto sync txt on save*: if syncing is enabled and if this is also enabled, then the txt file will automatically be synced whenever the tst file is saved.
 - *Disable overwrite dialog when syncing txt file*: if syncing is enabled, then each time you sync the txt file and the contents of the txt file and the tst file are different, a message box will pop up asking whether you really want to overwrite the txt file. Enabling this setting disables this message box. Only enable this feature if you know that you can safely alter the txt file.