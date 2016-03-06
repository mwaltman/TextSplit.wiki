# Exporting

Exporting the tst file is useful if you want to display your notes on a program that is not TextSplit. Exporting is currently only possible to txt files.

### Export to txt file

To export to a txt file, go to `File | Save as txt file...`. You will see the export options dialog as shown below.

![Export options window](https://raw.github.com/mwaltman/TextSplit/master/Misc/Wiki/ExportOptionsWindow.png)

- *Export txt file*: the file path to which the tst file will be exported. Press **Browse...** to select the directory and the file name of the txt file.
- *Slide delimiter*: the delimiter that is used to separate slides in the txt file. The delimiter can consist of multiple lines.
- *Display slide information*: enable this if you want to show a header (or footer) message above (or below) each slide. Enabling this will also enable the following controls.
 - *Information text*: the text that is placed in each slide. This text can consist of multiple lines. You can use the special string '$C$' to denote the current slide and '$T$' to denote the total number of slides in the info text.
 - *Position*: sets the information text either above or below the slide text in the txt file when exporting.
- *Open txt file after export*: enable this to immediately open the generated txt file after exporting is finished.

### Exporting example

Say that you have a tst file with the following slides:

> Slide 1:

>> Lorem ipsum dolor sit amet, 

>> consectetur adipiscing elit, 

>> sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

> Slide 2:

>> Ut enim ad minim veniam, 

>> quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

Then you open the export options dialog and you set the delimiter text to:

> &nbsp;

> //----------//

You also enable *Display slide information*, you select *Above slide text* as position and set the information text to:

> Slide: $C$ of $T$

> &nbsp;

If you then press **OK**, the txt file will look like this:

> Slide: 1 of 2

> &nbsp;

> Lorem ipsum dolor sit amet,

> consectetur adipiscing elit, 

> sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

> &nbsp;

> //----------//

> Slide 2 of 2

> &nbsp;

> Ut enim ad minim veniam, 

> quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.