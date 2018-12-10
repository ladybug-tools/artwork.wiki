This entry details the process for contributing new icons to this repository.

### Step 1 - Finding the Correct PDF File on this Repo

All Ladybug Tools icons are fundamentally vector graphics and live within vector PDF files found on this github repository.  All of these PDF files are editable in [Adobe Illustrator](https://en.wikipedia.org/wiki/Adobe_Illustrator) and the reason why we use `.pdf` files instead of `.ai` files is three-fold:

* **Simplicity** - The `.pdf` format is lighter than the `.ai` format and the `.ai` format offers no additional features that are needed to represent Ladybug Tools icons.
* **Flexibility** - The `.pdf` files on this repository are usable across many different versions of Illustrator, which greatly helps in cases where some of us are not able to upgrade as quickly as others.
* **Readability** - We wanted those in our community who do not have an Adobe Illustrator license to be able to view the original vector versions of the icons (in [Adobe Reader](https://get.adobe.com/reader/), for example).

Accordingly, in order to directly contribute an icon to this repository you must have a copy of [Adobe Illustrator](https://www.adobe.com/products/illustrator/free-trial-download.html) and open the correct PDF file on this repository in Illustrator.  If you do not have a copy of Adobe Illustrator but you have your icons in a vector format, [open an issue on this repository](https://github.com/ladybug-tools/artwork/issues/new) and we can discuss the best way to integrate your work.

Different PDF files are used for different types of contribution:
* [This PDF is for all Insect logos](https://github.com/ladybug-tools/artwork/blob/master/icons_bugs/all_bugs.pdf)
* [This PDF is for all Ladybug component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/ladybug/Ladybug.pdf)
* [This PDF is for all Honeybee component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/honeybee/Honeybee.pdf)
* [This PDF is for all Dragonfly component icons](https://github.com/ladybug-tools/artwork/blob/master/icons_components/dragonfly/Dragonfly.pdf)


### Step 2 - Adding Your Vector Graphic to the PDF File

Once you have found the correct PDF file, you have to add your new vector graphic to it.  You will notice that each icon exists on its own artboard in Illustrator and each artboard is 1.5" x 1.5". So, before adding your icon, be sure to make a new artboard using the artboard tool like so:


Each artboard is labeled with a custom name that helps identify it once it is exported from the PDF.  So, for your new icon, you must rename the artboard to reflect your new component using the artboard menu like so:


Artboard names should be all lower case with no spaces or special characters.  This artboard name will eventually be used to give your new icon a place in the [great pantheon of Ladybug Tools emojis](https://www.ladybug.tools/artwork/emoji_webpage/ladybug-emoji.html).  So choose your name wisely and keep it succinct.

Once your artboard is all set up, past your vector graphic onto the artboard and save the PDF file.


### Step 3 - Export a PNG Graphic of Your Icon

While you will find that many different formats of the icons exist on this repository, we at least recommend you export a typical `.png` graphic to the `png` subfolder next to the PDF that you have edited before sending your pull request.

To do this, go to **File > Export** and select to export the graphic as a PNG.  Check 'Use Artboards' to ensure that your icon image is exported with the correct proportions.

To stop Illustrator from exporting all of the icons and artboards in the PDF file, choose the 'Range' option at the bottom of the dialog and just select the last artboard.

Finally, to avoid having the file name in the name of your exported PNG, set the file name in the dialog to _.  This underscore can be easily removed in the resulting exported file and, in cases where you are batch exporting several icons, you can use the [strip_out_underscores.py]() script to strip out all underscores from the file names.

Send your resulting changes to the PDF and PNG in a pull request. And that's it! 