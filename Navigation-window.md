# Navigation window

The navigation window is the main window that is used to control what happens in the [display windows](https://github.com/mwaltman/TextSplit/wiki/Display-window).

### Window layout

![Navigation window](https://raw.github.com/mwaltman/TextSplit/master/Misc/Wiki/NavigationWindow2.png)

1. *Current window*: displays the name of the currently focused display window
- *Create/remove slide controls*:
 - **Add Slide After**: adds an empty slide after the currently visible slide.
 - **Add Slide Before**: adds an empty slide before the currently visible slide.
 - **Add Slide to Begin**: adds an empty slide before the first slide.
 - **Add Slide to End**: adds an empty slide after the last slide.
 - **Remove Slide**: removes the currently visible slide, if there is more than one slide.
- *Slide navigation controls*:
 - **Slide navigation arrows**: these control which slide is currently visible. **>** and **<** go to the next and previous slide, and **>>** and **<<** go to the last and first slide.
 - **Slide index input window**: this displays the index of the currently visible slide and allows you to go to any slide by inputting the slide index.
- *Miscellaneous controls*:
 - **Toggle editing**: this button enables or disables the ability to edit the slides. Disabling the ability to edit prevents accidentally altering the text.
 - **Toggle hotkeys**: this button enables or disables the global hotkeys. Disabling the hotkeys prevents you from navigating the slides while TextSplit is not in focus.
- *Sync controls*:
 - Updated icon: if syncing is enabled, this icon displays a green check mark if the contents of the tst file and of the txt file are the same and a red cross if they are different. A red cross indicates that either the txt file or the tst file need to be synced.
 - **Sync txt**: if syncing is enabled, this sets the contents of the txt file to that of the tst file.
 - **Sync tst**: if syncing is enabled, this sets the contents of the tst file to that of the txt file.

### Tips

- If you close the navigation window while one or more display windows are still opened, then TextSplit will attempt to reopen them automatically whenever TextSplit is restarted.
- If syncing is enabled, then you can view the synced txt file by right clicking on the **Sync txt** button and pressing `Open txt file` in the context menu.