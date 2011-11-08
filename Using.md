# Using the gPodder bundle

## About
This is a native (no X11) OS X 10.6 version of [gPodder](http://gpodder.org) as a standalone application.
It builds on the good work from jralls on [GTK+/OSX](http://live.gnome.org/GTK+/OSX), to build a native GTK stack on OS X and package a GTK application as an Mac OS X application.
And of course, it wouldn't be there for the existence of gPodder itself, thanks to Thomas Perl and the other gPodder contributors.

Currently there is a bundle for gPodder 2.20 (gPodder.zip) and a bundle for gPodder 3.3.0 (gPodder-3.0.0_0.zip).
Neither of them are (yet) endorsed by the gPodder team.

**BE WARNED**
It has not been tested !! Well it runs on my computer, that's all I can tell.

## Requirements
* a Mac with a 64 bits x86 hardware (eg. Intel Core 2 Duo);
* Snow Leopard (10.6) ; it may work with Lion, but I have not heard about any success. 

## Instructions
1. Download the zip from [here](https://github.com/downloads/elelay/gpoder-osx-bundle/gPodder-3.0.0_0.zip).
1. Unzip and see the friendly violet icon
1. Double-click to run, and if it works, you might want to copy it to _Applications_

**If you had an older version of gPodder (2.xx)**, you'll have to upgrade your configuration.

To do so:

1. Remove the `gPodder` directory that just appeared in your home directory;

1. open a Terminal (Application > Utilities > Terminal);

1. drag and drop the gPodder application in the Terminal window;

1. remove the whitespace at the end of the command line by hitting backspace and add `/Contents/MacOS/gpodder-migrate2tres`. To be sure, remove the end of `migrate2tres` and hit tab to see it completed

1. hit enter

1. You should be presented with such text :

 > Would carry out the following actions:
 >
 >      Move downloads from /Users/whatsyourname/gpodder-downloads
 >                       to /Users/whatsyourname/gPodder/Downloads
 >
 >      Convert database from /Users/whatsyourname/.config/gpodder/database.sqlite
 >                         to /Users/whatsyourname/gPodder/Database
 >
 >
 >Continue? (Y/n) 

1. Then type `y` and press Enter. The script will end by saying

>Done. Have fun with gPodder 3!

