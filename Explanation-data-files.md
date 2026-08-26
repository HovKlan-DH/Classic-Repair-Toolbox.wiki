Go to [Wiki Home](https://github.com/HovKlan-DH/Classic-Repair-Toolbox/wiki).

_CRT_ has many different data data files, where it will read its various information from, like hardware, board, components, highlights, schematic images and KiCad data etc. The "humanly written" data files are primarily Excel, which is used as the data format, as this is fairly straightforward for the most to work with.

Different files and folders:

* [Main Excel](Main-Excel)
* [Board Excel](Board-Excel)
* [Board JSON](Board-JSON)
* [KiCad folder](KiCad-folder)
* [Scope baseline folder](Scope-baseline-folder)





# Introduction to labelling

The data editing for the Excel files are pretty easy and is kind of "_just do it_", but the labelling (highlighting) of the components can be a little tricky, so hereby some documentation for how to do it.


# Software used for labelling

For labelling the components in the schematics  I have discovered the open source web application [VGG Image Annotator](https://www.robots.ox.ac.uk/~vgg/software/via/) version **2.0.12** (henceforward named _VIA_). The tool is quite handy and easy to use, once you learn its way of working. It will output a JSON file, which then can be [converted into Excel format](https://commodore-repair-toolbox.dk/convert-via-to-excel/) and this data can then be used directly in the level 2 data file, for the worksheet `Component highlights`.


# Prerequisites how to do labelling

* Inside the `Tools` folder the _VIA_ web application is located - open the `via.html` file in your browser.
* Inside each `Data\{Hardware}\{Board}` folder the JSON source files used for labelling are located.


# Step-by-step guide

* Find the _VIA_ tool and open the file `via.html` in your browser.
* Open one of the JSON files in the `Data\{Hardware}\{Board}` folder.
* _VIA_ will now state that "File Not Found":
  * In the left-side file panel, select the filename.
  * Click the right-side link, "browser's file selector" and find the correct image file.
  * It should now load the image and show all the labeling.
* Do your changes ...
* Save the _VIA_ project file and overwrite the existing JSON file.
* Go to [https://commodore-repair-toolbox.dk/convert-via-to-excel/](https://commodore-repair-toolbox.dk/convert-via-to-excel/) to convert the _VIA_ JSON file to Excel.
* Upload the JSON file and download the Excel file it will provide.
* Copy/paste the data from the downloaded Excel file into the level 2 Excel file, in the worksheet `Component highlights`:
  * Do note that the downloaded Excel does NOT provide the correct value for the "Schematic name" column!
  * You need to use the "Schematic name" from the worksheet "Board schematics" for that.

Go to [Wiki Home](https://github.com/HovKlan-DH/Classic-Repair-Toolbox/wiki).