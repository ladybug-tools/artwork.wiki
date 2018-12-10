This entry details the process for contributing new icons to this repository.

### Step 1 - Finding the Correct PDF File on this Repo

All Ladybug Tools icons are fundamentally vector graphics that live within the PDF files found on this github repository.  All of these PDF files are editable in [Adobe Illustrator](https://en.wikipedia.org/wiki/Adobe_Illustrator) so, in order to directly contribute an icon to this repository, you must have a copy of Adobe Illustrator and open the correct PDF file on this repository in Illustrator.  If you do not have a copy of Illustrator but you have your icons in a vector format, [open an issue on this repository](https://github.com/ladybug-tools/artwork/issues/new) and we can discuss the best way to integrate your work.

Different PDF files are used for different types of contribution:
* [This PDF is for all Insect logos](https://github.com/ladybug-tools/artwork/blob/master/icons_bugs/all_bugs.pdf)
* [This PDF is for all Ladybug component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/ladybug/Ladybug.pdf)
* [This PDF is for all Honeybee component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/honeybee/Honeybee.pdf)
* [This PDF is for all Dragonfly component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/dragonfly/Dragonfly.pdf)


### Step 2 - Adding Your Vector Graphic to the PDF File

Once you have found the correct PDF file, you have to add your new vector graphic to it.  You will notice that each icon exists on its own artboard in Illustrator and each artboard is 1.5" x 1.5". So, before adding your icon, be sure to make a new artboard using the artboard tool like so:
![Create A New Artboard](https://user-images.githubusercontent.com/5567574/49765832-984e4280-fca1-11e8-8e90-e5193a45904f.gif)

Each artboard is labeled with a custom name that helps identify it once it is exported from the PDF.  So, for your new icon, you must rename the artboard to reflect your new component using the artboard menu like so:
![1_rename_artboard](https://user-images.githubusercontent.com/5567574/49765945-e2cfbf00-fca1-11e8-9534-15924883c53e.gif)
Artboard names should be all lower case with no spaces or special characters.  This artboard name will eventually be used to give your new icon a place in the [great pantheon of Ladybug Tools emojis](https://www.ladybug.tools/artwork/emoji_webpage/ladybug-emoji.html).  So choose your name wisely and keep it succinct.

Once your artboard is all set up, paste your vector graphic onto the artboard and save the PDF file.
![2_paste_icon](https://user-images.githubusercontent.com/5567574/49765991-fb3fd980-fca1-11e8-9a7d-b578bbd58888.gif)

### Step 3 - Export a PNG Graphic of Your Icon

While you will find that many different formats of the icons exist on this repository, we at least recommend you export a typical `.png` graphic to the `png` subfolder next to the PDF that you have edited before sending your pull request.  To do this, go to **File > Export** and select to export the graphic as a PNG.  Check 'Use Artboards' to ensure that your icon image is exported with the correct proportions.
![3_export_png](https://user-images.githubusercontent.com/5567574/49766038-13aff400-fca2-11e8-9d85-7e8e094c9d46.gif)

To stop Illustrator from exporting all of the icons and artboards in the PDF file, choose the 'Range' option at the bottom of the dialog and just select the last artboard.  Finally, to avoid having the file name in the name of your exported PNG, set the file name in the dialog to _.  This underscore can be easily removed in the resulting exported file and, in cases where you are batch exporting several icons, you can use the [strip_out_underscores.py](https://github.com/ladybug-tools/artwork/blob/master/scripts/strip_out_underscores.py) script to strip out all underscores from the file names.
![4_select_artboard](https://user-images.githubusercontent.com/5567574/49766061-21657980-fca2-11e8-8638-4f8fec1d0068.gif)

Send your resulting changes to the PDF and PNG in a pull request. And that's it! 