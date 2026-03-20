### Welcome to my MO2 Steam Deck notes!
Just some Bits and Bobs I use in case anyone finds them useful.  
&nbsp;

#### MO2 Steam Deck touchscreen crash fix
https://gist.github.com/gmvi/4a7828ed90da2dc84c4edb1de34e29f1  
Requires updating sudoers. Follow the instructions.  
&nbsp;

#### [Coming Soon] My MO2 plugin collection (only tested under proton/wine)
Plugins for the MO2-under-wine issue where nxm links don't work, for working with manually downloaded files. For now you can place downloaded mods into the MO2 downloads folder and use the existing [Mod Auto-Installer](https://www.nexusmods.com/site/mods/799). Then delete them or store them somewhere. Or symlink the whole MO2 downloads folder out of the MO2 install: In Dolphin you can drag the folder where you want it (like the SD card), then drag it back to the MO2 install folder and select "Link here".

##### [Coming Soon] MO2 Filename Version Fixer
Like Mod Version Fixer, but parses version info according to filenames instead of the nexus metadata from the MO2 downloads system

##### [WIP] MO2 File Watcher Auto-Installer
Configurable auto-install utility for convenience when nxm linking doesn't work. Compatible with Mod Auto Installer  
&nbsp;

#### [Coming Soon] My Steam Deck mo2-linux-installer wrapper(s)
Wrapper script for how I like to configure mo2-linux-installer v6 (bash version). And my testing harness for the v7 python rewrite but you don't want to use that.