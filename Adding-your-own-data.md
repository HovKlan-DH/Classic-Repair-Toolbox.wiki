The _Commodore-Repair-Toolbox_ (_CRT_ henceforward) documentation covered in this chapter, will be for how to add or modify your own data.

> [!CAUTION]
> Please do note that the data files have not yet reached its final maturity level, and by then its format _could_ change in a nearby future release!


# Introduction to labelling

The data editing for the Excel files are pretty easy and is kind of "_just do it_", but the labelling (highlighting) of the components can be a little tricky, so hereby some documentation for how to do it.


# Software used for labelling

For labelling the components in the schematics  I have discovered the Windows open source application [VGG Image Annotator](https://www.robots.ox.ac.uk/~vgg/software/via/) version **2.0.12** (henceforward named _VIA_). The tool is quite handy and easy to use, once you learn its way of working. It will output a JSON file, which then is [converted into Excel format](https://commodore-repair-toolbox.dk/convert-via-to-excel/) and this data can then be used directly in the level 2 data file for the worksheet `Component highlights`.


# Prerequisites

* Inside the `Tools` folder the _VIA_ web application is located - open the `via.html` file in your browser.
* Inside each `Data\{Hardware}\{Board}` folder the JSON source files used for labelling are located.


# Step-by-step guide

1) Find the _VIA_ tool and open the file `via.html` in your browser.
2) Open one of the JSON files in the `Data\{Hardware}\{Board}` folder.
3) _VIA_ will now state that "File Not Found":
  3a) In the left-side file panel, select the filename.
  3b) Click the right-side link, "browser's file selector" and find the correct image file.
  3c) It should now load the image and show all the labeling.
5) Do your changes ...
6) Save the _VIA_ project file and overwrite the existing JSON file.
7) Go to [https://commodore-repair-toolbox.dk/convert-via-to-excel/](https://commodore-repair-toolbox.dk/convert-via-to-excel/) to convert the _VIA_ JSON file to Excel.
8) Upload the JSON file and download the Excel file it will provide.
9) Copy/paste the data from the downloaded Excel file into the level 2 Excel file, in the worksheet `Component highlights`:
  9a) Do note that the downloaded Excel does NOT provide the correct value for the "Schematic name" column!
  9b) You need to use the "Schematic name" from the worksheet "Board schematics" for that.
