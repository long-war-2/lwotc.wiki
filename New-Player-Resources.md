
***
_The information below is based on vanilla XCOM2 WotC and Long War 2. It is still mostly applicable, although as the mod progresses many things will likely be re-balanced/changed. Clearly there will be some info that is not applicable but it should still a good place to start._

### XCOM 2, WotC, and LWotC Folder Paths

* **Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame** - this is the Default game folder, unless you know what you are doing don't touch this.

* **My Documents\My Games\XCOM2 War of the Chosen\XComGame** - this is the folder where XCOM 2 pulls all of its configuration to run the game, it also saves your configuration profile, savegame data, photobooth, and character pools. Mods make changes to these files through ini file edits located in their own config folders.

* **SteamApps\workshop\content\268500\xxxxxxx** - Mods that you subscribe to on Steam are located here. The mod's folder is the last number in the Steam link to the mod, for example the config files for https://steamcommunity.com/sharedfiles/filedetails/?id=1293725945 are located in **SteamApps\workshop\content\268500\1293725945**

* **Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods\LongWarOfTheChosen\Config** - is the location for LWotC files. Some other mods may asked to be installed here. Make sure that you add this path to the AML (See Below)

### Launch Arguments

These are some useful modifications to the launch parameters of XCOM2:

* -allowconsole - allows the use of console commands
* -log - generates the launch log in a pop up window if you want  to monitor the game's progress in a separate window.
* -autodebug - seems to help reduce crashes in some cases, not 100% what it actually does in this instance 
* -nostartupmovies - no start up movies
* -noRedScreens - stops the game from throwing Red Screen errors (these are errors that do not necessarily break the game, and can mostly be ignored by the player. They are really for mod authors and testers.
* -review - switches off the debug shell screen and present the player with the final shell screen by default.
* -regenrateinis - Don't use this setting it breaks everything when used incorrectly. If you need to regenerate your ini files just delete the *My Documents\My Games\XCOM2 War of the Chosen\XComGame\config" folder.



### General XCOM Resources

* [Murphy's Laws (X-COM)](https://www.ufopaedia.org/index.php/Murphy's_Laws_(X-COM)) (_This is a running joke and is not not meant to be serious_)

* [Storyline Missions (XCOM2)](https://www.ufopaedia.org/index.php/Storyline_Missions_(XCOM2))

* [XCOM 2 Vanilla Missions](https://xcom.fandom.com/wiki/Missions_(XCOM_2))

* [XCOM 2: War of the Chosen – All New Mission Types Explained](https://gameranx.com/features/id/118053/article/xcom-2-war-of-the-chosen-all-new-mission-types-explained/)

* [Meet The Chosen](https://xcom.fandom.com/wiki/The_Chosen)

### Alternative Mod Launcher
The [AML](https://github.com/X2CommunityCore/xcom2-launcher/releases) is almost required for playing modded XCOM2, there is really no reason not to use it. Their discord is [here](https://discord.gg/tBcQ97j). The key to using the AML is to understand the file folder paths where everything XCOM2 related lives on your computer. 99% of all problems can be traced back to incorrect file paths.

These are the two most basic paths to include: https://imgur.com/6KnOyeC

* **SteamApps\workshop\content\268500**

* **Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods**

**Some AML Tips**

* Check the "unhide mods" option if you are missing mods from your list

* You can create separate AML profiles based on how/what you are playing, i.e. a basic LWotC profile, a heavily modded LWotC profile, a vanilla XCOM WotC profile, etc..

* Create a profile with just LWotC, the included Beta Highlander, and the required mods, then load it whenever you are instructed to launch the mod with only required mods installed.

* Verfiy that you only ever have one Community Highlander activated. There are several versions and you only want to use the one that comes with LWotC (at least until the HL on the Steam Workshop is updated).

* You can easily modify the config files for any mod within AML using the built in text editor.


### Long War 2 Resources

* [Pavonis Long War 201 Forum](http://www.pavonisinteractive.com/phpBB3/viewforum.php?f=20)

* [Long War 2 Unofficial Compendium of Tips and Observations](https://drive.google.com/file/d/1P2hFqVSEZ1VrUgTytFoBWr_jhtXkQt8v/view)

* [How to Detect Missions](https://www.youtube.com/watch?v=l7QeArG2xXI&list=PLesIE_v8rF22m9iNgvHVFCOQh3oHLZJ67)

* [Introduction to Long War 2 - Infiltration Guide, Gameplay Tips, Legend Let's Play for the XCOM 2 Mod](https://www.youtube.com/watch?v=Mn78E_7ZJes&feature=youtu.be)

* [Haven Management Tutorial for LW2 / Long War of the Chosen](https://www.youtube.com/watch?v=4XSLjOd6WIs)

* [The Graze Band Explained](http://www.pavonisinteractive.com/phpBB3/viewtopic.php?f=20&t=23695)

* [LW2 Tech Tree - Detailed (Download)](https://www.dropbox.com/s/bbgyx7907vsd5x8/XCOM%202%20Long%20War%20Tech%20Tree.png?dl=0)

* [LW2 Tech Tree - Simplified (Download)](https://www.dropbox.com/s/7lvi5ewn9m3wabm/XCOM%202%20Long%20War%20Tech%20Tree%20no%20stats.png?dl=0)
### Long War 2 UFOpaedia

* [Console Commands](https://www.ufopaedia.org/index.php/Console_Commands_(LW2))

* [Haven Management](https://www.ufopaedia.org/index.php/Haven_Management_(LW2))

* [Missions](https://www.ufopaedia.org/index.php/Missions_(LW2))

* [Infiltration](https://www.ufopaedia.org/index.php/Infiltration_(LW2))

* [Dark Events](https://www.ufopaedia.org/index.php/Dark_Events_(LW2))

* [Advent's Agenda](https://www.ufopaedia.org/index.php/ADVENT%27s_Agenda_(LW2))

* [Reinforcements](https://www.ufopaedia.org/index.php/Reinforcements_(LW2))

* [LW2 Mechanics](https://www.ufopaedia.org/index.php/Mechanics_(LW2))

* [Beginners guide to modding LW2 ini files](https://www.ufopaedia.org/index.php/Customizing_LW2)

* [Storyline Missions (LW2)](https://www.ufopaedia.org/index.php/Storyline_Missions_(LW2))

* [LW2 Troubleshooting](https://www.ufopaedia.org/index.php/Troubleshooting)



### Long War of the Chosen Resources

_The early stages of documentation specific to LWotC_

* [Long War of the Chosen 101](https://www.reddit.com/r/LongWar101/comments/e6k8bw/long_war_of_the_chosen_101/) 

### Applications
 
* [Winmerge](https://winmerge.org/) _PROTIP: Use this to compare two INI files. So you can save your edits to an existing INI file and when you update just open the new IN I file and your old file to compare the changes. This is also great to see what changed after an LWotC update._

* [Notepad++](https://notepad-plus-plus.org/) _the de facto leader in text editors for non-programmers._



### Discord

* [LWOTC Discord](https://discord.gg/Rj5SJtx)

* [XCOM Discord - #longwar2-and-lwotc](https://discord.gg/DZ6Wbx6)

* [XCOM 2 Modding - #lwotc](https://discord.gg/amKVKsM)

### Reddit

* [/r/LWotC](https://www.reddit.com/r/LWotC/)

* [/r/xcom](https://www.reddit.com/r/Xcom/)

* [/r/xcom2mods](https://www.reddit.com/r/xcom2mods/)
***
