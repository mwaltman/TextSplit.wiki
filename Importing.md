# Importing

Importing is useful if you want to convert an existing text file into a slideshow. Importing is currently only possible for txt files.

### Import from txt file

To import from a txt file, go to `File | Import from txt file...`. You will see the import options dialog as shown below.

![Import options window](https://raw.github.com/mwaltman/TextSplit/master/Misc/Wiki/ImportOptionsWindow.png)

- *Import txt file*: the path to the txt file that is being imported. Press **Browse...** to select a txt file.
- *Save as new tst file*: by default, the text slides that are created when importing are saved in the currently focused tst file and will overwrite the current text slides. A message box will pop up warning you that the text slides will be overwritten. If this setting is enabled, the text slides will not be overwritten, and instead they will be saved to a new tst file.
 - *Export tst file*: if *Save as new tst file* is enabled, then this will indicate the file path to the newly created tst file. Press **Browse...** to select the directory and the file name of the tst file.
- *Slide delimiter*: the delimiter that is used to separate slides in the txt file. The delimiter can consist of multiple lines.

### Importing example

Say that you have a txt file that looks like this:

> Lorem ipsum dolor sit amet,

> consectetur adipiscing elit, 

> sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

> &nbsp;

> //----------//

> &nbsp;

> Ut enim ad minim veniam, 

> quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Then you open the import settings dialog and you set the delimiter text to:

> &nbsp;

> //----------//

> &nbsp;

Then if you press **OK**, the tst file will contain the following slides:

> Slide 1:

>> Lorem ipsum dolor sit amet, 

>> consectetur adipiscing elit, 

>> sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

> Slide 2:

>> Ut enim ad minim veniam, 

>> quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.