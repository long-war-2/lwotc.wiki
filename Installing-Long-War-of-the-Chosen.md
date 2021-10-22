If you would like to play test Long War of the Chosen, first: thank you! It's much appreciated.

To get going with the mod, just follow the installation steps below. If you run into issues, check out the [Troubleshooting Guide](https://docs.google.com/document/d/1EEZqmzCQQoprh3sDFZQZyiuyRE8I_lsA7Z8pHTSRuzU/edit?usp=sharing).

# Installation steps

 1. **Unsubscribe from the [X2WOTCCommunityHighlander](https://steamcommunity.com/sharedfiles/filedetails/?id=1134256495) mod if you're subscribed to it. Don't worry, the version that comes with LWOTC (and is required by LWOTC) is backwards compatible with the version on the Workshop.**

 2. Download either the latest Dev build or the LWOTC beta 4.1 stable release from [Nexus Mods](https://www.nexusmods.com/xcom2/mods/757/?tab=files). The full releases include Long War of the Chosen itself and a custom version of the Community Highlander.

 3. Unpack the zip archive to your `Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods` directory (on Windows). If the 'Mods' directory doesn't exist, create it first.

    You should end up with the directories `...\XCom2-WarOfTheChosen\XComGame\Mods\LongWarOfTheChosen` and `...\XCom2-WarOfTheChosen\XComGame\Mods\X2WOTCCommunityHighlander`.

    **Upgrading from an earlier version of LWOTC** Remove any existing `LongWarOfTheChosen` and `X2WOTCCommunityHighlander` folders from the 'Mods' directory before unpacking the new ones.

    **Mac users** See Feral Interactive's instructions on ["installing mods that you have downloaded"](https://support.feralinteractive.com/en/mac-linux-games/xcom2/faqs/modding_steam_full/) for Mac OS X

    Mac Note: do NOT unpack to the wotc directory, follow these instructions literally. `defaultmodoptions.ini` should look like this: 

    `[Engine.XComModOptions]`

    `ActiveMods="X2WOTCCommunityHighlander"`

    `ActiveMods="LongWarOfTheChosen"`

    **Linux users** See Feral Interactive's instructions on ["installing mods that you have downloaded"](https://support.feralinteractive.com/en/mac-linux-games/xcom2/faqs/modding_linux/) for Linux

 4. Download and install the latest release of the [Alternative Mod Launcher](https://github.com/X2CommunityCore/xcom2-launcher/releases). In AML's settings, [make sure there are at least two paths to mod directories - one for the workshop mods, the other for local mods.](https://i.imgur.com/Wb9Dy9w.png)

 5. Subscribe to all the mods in the [[LWOTC] Required Mods](https://steamcommunity.com/sharedfiles/filedetails/?id=1921971985) collection on the Steam Workshop.

 6. Delete all the files in `Documents\My Games\XCOM2 War of the Chosen\XComGame\Config` (don't worry, these will be regenerated when you start the game).

    **Important** Do _not_ delete the config files in the game directory, i.e. `Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Config` - the game will fail to start if you do.

    **Linux users** Delete `~/.local/share/feral-interactive/XCOM 2 WotC/VFS/Local/my games/XCOM2 War of the Chosen/XComGame/Config`

 7. Start the game with **only** the _Long War of the Chosen_ and _X2WOTCCommunityHighlander_ mods selected, as well as the required mods listed in step 5.

    If you see a "Long War (LWOTC)" button on the main menu, you're good to go!

    If you see a "New Game" button instead, exit the game completely and launch it again. The "New Game" button should now be replaced by "Long War (LWOTC)". If that's not the case, see the [Troubleshooting Guide](https://docs.google.com/document/d/1EEZqmzCQQoprh3sDFZQZyiuyRE8I_lsA7Z8pHTSRuzU/edit?usp=sharing).

 8. You can now exit and enable all other mods, consider subscribing to the [recommended list of LWOTC mods](https://steamcommunity.com/sharedfiles/filedetails/?id=1878558598) for a better experience.

 9. If you get an "Enable Tutorial?" pop-up, click "Disable Tutorial". **Doing otherwise will enable the Tutorial, which will brick your campaign**.

 10. If you get a "Disable War of The Chosen Introduction?" pop-up then click "Disable Introduction" **Doing otherwise will enable Lost and Abandoned, which will brick your campaign**.


**Note**

 1. Please do not play with Iron Man enabled! LWOTC is still in development and needs reproducible examples to help fix bugs. Iron Man makes it much harder to get a save file that reproduces a specific problem (plus the developers have to play with Iron Man enabled too).
 2. Enable auto saving, so you almost always have easy access to a save file that reproduces any bug you encounter.
 3. Make sure LWOTC is installed to `...\XCom2-WarOfTheChosen\XComGame\Mods\` not `...\XCom2\XComGame\Mods\`.
 4. If you want to install Dev 28.2 version, [The Community Promotion Screen](https://steamcommunity.com/sharedfiles/filedetails/?id=2550561145&searchtext=community+promotion) is no longer part of the LWOTC package: **you must subscribe to [it](https://steamcommunity.com/sharedfiles/filedetails/?id=2550561145&searchtext=community+promotion) on Steam Workshop and activate it with Dev 28.2**.


## Mods, Compatibility, and Extra Steps.

For a full list of mods and information, we have a HUGE [[community-maintained list of mods and their compatibility|Mod-compatibility-(community-maintained)]]. However, there are a few mods the LWOTC team would like to explicitly talk about.

**Mods you should not be using with LWOTC**

 1. These mods are already integrated into LWOTC. 

    * [Detailed Soldier Lists](https://steamcommunity.com/sharedfiles/filedetails/?id=1128263618&searchtext=Detailed+soldier)
    * [WOTC New Promotion Screen By Default](https://steamcommunity.com/sharedfiles/filedetails/?id=1124609091)
    * [Revival Protocol Fixes](https://steamcommunity.com/sharedfiles/filedetails/?id=1123037187)
    * [Dedicated Pistol Slot](https://steamcommunity.com/sharedfiles/filedetails/?id=1705464884)
    * [LW2: View Infiltrating Squad](https://steamcommunity.com/sharedfiles/filedetails/?id=897020660&searchtext=View+Infiltrating+Squad)
    * [LW2 Information Display](https://steamcommunity.com/sharedfiles/filedetails/?id=925598042&searchtext=LW2+Information+Display)
    * [Show Infiltration percentage in Squad Select](https://steamcommunity.com/sharedfiles/filedetails/?id=888102133&searchtext=Show+Infiltration+percentage+in+Squad+Select)
    * [LW2: Better Squad Icon Selector](https://steamcommunity.com/sharedfiles/filedetails/?id=848382778)


 2. These mods (and arguably any mods that require these) may cause crashes when launching some missions in LWOTC. That said, we welcome anyone giving them a try, since it's been a while since we tested them.

    * ~~[Missing Packages Fix + Resources](https://steamcommunity.com/sharedfiles/filedetails/?id=1124064427&searchtext=missing+packages+)~~ This seems to be OK.
    * [Missing Packages Fix - Parcels and Maps Edition](https://steamcommunity.com/sharedfiles/filedetails/?id=1140305914&searchtext=missing+packages+)

    
**Mods the LWOTC team wants to explicitly recommend to you.** 
    
 1. List of mods we strongly recommend:

    * [\[WOTC\] Stats on New Promotion Screen](https://steamcommunity.com/sharedfiles/filedetails/?id=1716973380)

    * [\[WotC\] Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=667104300) 
    Provides a "Mod Settings" button on the XCOM 2 options menu that gives you access to configuration settings for various mods, including robojumper's Squad Select. Additionally, many mods use it to allow the player to configure them.

  
 2. List of Quality of Life mods that work OK with LWOTC, and we recommend.
    
    * [\[WOTC\] Additional Icons](https://steamcommunity.com/sharedfiles/filedetails/?id=1127409511)
    Lets you see enemy Damage Range, Aim, Movement, and HP on the map.

    * [Free Camera Rotation](https://steamcommunity.com/sharedfiles/filedetails/?id=616359783)
    Lets you move the camera at 30 or 45 Degree intervals instead of 90 Degree ones. Note that it overrides the Target Preview key by default, so we recommend you edit the mod's *XComInput.ini* file and disable or rebind the entry for "LeftAlt" (just put a `;` at the start of the line to disable it).

    * [Evac All - WOTC](https://steamcommunity.com/sharedfiles/filedetails/?id=1126395106)
    Adds a command to Evac all units in the Evac zone.

    * [Gotcha Again](https://steamcommunity.com/sharedfiles/filedetails/?id=1124288875)
    Adds various Icons and Indicators to let you know things like who you're flanking, line of sight to allies, triggering enemy overwatch, and more.

    * [TacticalUI Kill Counter](https://steamcommunity.com/sharedfiles/filedetails/?id=749138678)
    Lets you see how many enemies are still active so you don't have to remember them all. After you build a shadow chamber, also lets you know how many are inactive.

    * [Yet another F1](https://steamcommunity.com/sharedfiles/filedetails/?id=934236622)
    Lets you press F1 to see very detailed information on your target.



 5. You can use the [Extended Information!](https://steamcommunity.com/sharedfiles/filedetails/?id=1183444470) mod, but you will need to open the mod settings for Extended Information and *disable* anything related to Aim Assist.

**Optional mod for bug fix.** 

 1. You can use the [Reliable Ever Vigilant](https://steamcommunity.com/sharedfiles/filedetails/?id=2071833199&searchtext=vigilant) mod to avoid [the bug](https://github.com/long-war-2/lwotc/issues/496) where Ever Vigilant perk activates pistol overwatch instead of primary weapon overwatch when soldier has a pistol.



*Note* You can find previous versions of the LWOTC mod [here](https://www.dropbox.com/sh/nifccwxoz2eh1zh/AAA4EFRxisF-gjvMA9bCE27Wa?dl=0).

## Reporting issues

You will encounter problems in the game. [There are known ones already](https://github.com/long-war-2/lwotc/issues). If you would like to report an issue, please follow these steps:

 1. If you're having problems starting the game or a mission, try clearing your config directory (_Documents\My Games\XCOM2 War of the Chosen\XComGame\Config_) and moving your _profile.bin_ file out of the _SaveData_ directory (which is next to the _Config_ folder)

 2. Check out the [Troubleshooting guide](https://docs.google.com/document/d/1EEZqmzCQQoprh3sDFZQZyiuyRE8I_lsA7Z8pHTSRuzU/edit) for more advice.

 3. [Create an issue](https://github.com/long-war-2/lwotc/issues) in this GitHub repository if you're still having issues.

 4. Attach a zipped save file that replicates the problem if possible. If you have an autosave, please load it and then save it explicitly with an meaningful name.

 5. Provide as much information as you can, including what other mods you have enabled, the steps that reproduce the problem, what the impact of the problem is, and so on.
