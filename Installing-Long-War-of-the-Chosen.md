If you would like to play test Long War of the Chosen, first: thank you! It's much appreciated.

The game needs a lot of play testing to discover issues that appear later in a campaign than just within the first month. We also need to find out how it interacts with the new WOTC features, like the Chosen. We're particularly interested in game-breaking bugs or major balance issues.

To get up and running, just follow these instructions:

 1. Download the [mod package](https://github.com/long-war-2/lwotc/releases/tag/v1.0-beta-1) for the current version. This includes Long War of the chose, and a custom version of Community Highlander.

 2. Unpack the Zip archive to your `Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods` directory. Some people mistake this, make sure it's correct! Normally, the 'Mods' folder won't exist inside XComGame so just create it, and place the unzipped LongWarOfTheChosen and X2WOTCCommunityHighlander folders inside.

    **Note on updating** Completly nuke / Remove any `LongWarOfTheChosen` or `X2WOTCCommunityHighlander` folders from the Mods folder before unpacking the new ones. The community highlander that comes in the LWOTC beta distribution is compatible with the published 1.18.2 highlander version and the current beta highlander, but not other custom/patched versions of it.

 3. Unsubscribe from [X2WOTCCommunityHighlander](https://steamcommunity.com/sharedfiles/filedetails/?id=1134256495) if you're subscribed to it.

 4. Subscribe to these required mods:

    * [Better Second Wave Mod Support](https://steamcommunity.com/sharedfiles/filedetails/?id=1149493976)​ by -bg-
    * [[WOTC] Revert Overwatch Rules Change](https://steamcommunity.com/sharedfiles/filedetails/?id=1127539414)​ by Charmed
    * [WotC: robojumper's Squad Select](https://steamcommunity.com/sharedfiles/filedetails/?id=1122974240)​ by robojumper 

 5. Go to your My Documents folder / My Games / XCOM2 War of the Chosen / XComGame / Config and Delete all Config files.

 6. Start the game with ONLY the _Long War of the Chosen_ and _X2WOTCCommunityHighlander_ mods selected, as well as the required mods listed in step 4. When on the title screen, it should say new game. Exit the game completely, and relaunch. If it now says Long War 2 instead of _New Game_ then Congratulations! Your good to go.

======**Extra Steps**======

    Avoid these mods as they may cause crashes when launching some missions in LWOTC:

    * Missing Packages Fix + Resources
    * Missing Packages Fix - Parcels and Maps Edition

    That said, we welcome anyone giving them a try, since it's been a while since we tested them.

    We strongly recommend you subscribe to and enable these mods:

    * ~~[\[WOTC\] New Promotion Screen By Default](https://steamcommunity.com/sharedfiles/filedetails/?id=1124609091)~~ **Edit** This is now integrated into LW2 [WOTC]
    * [\[WOTC\] Stats on New Promotion Screen](https://steamcommunity.com/sharedfiles/filedetails/?id=1716973380)
    * [\[WotC\] Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=667104300) - provides a "Mod Settings" button on the XCOM 2 options menu that gives you access to configuration settings for various mods, including robojumper's Squad Select

    You can use the [Extended Information!](https://steamcommunity.com/sharedfiles/filedetails/?id=1183444470) mod, but you will need to follow these steps to do so:

    * Edit the LWOTC] config file _XComPerfectInformation.ini_ and change the `ENABLE_PERFECT_INFORMATION` entry to `false`
    * Open the mod settings for Extended Information and *disable* anything related to Aim Assist

    These quality of life mods seem to work OK with LWOTC if you want to use them:
    
    * [\[WOTC\] Additional Icons](https://steamcommunity.com/sharedfiles/filedetails/?id=1127409511)
    * [Improved Camera Rotation Updated WotC](https://steamcommunity.com/sharedfiles/filedetails/?id=1138296118)
    * [Evac All - WOTC](https://steamcommunity.com/sharedfiles/filedetails/?id=1126395106)
    * [Gotcha Again](https://steamcommunity.com/sharedfiles/filedetails/?id=1124288875)
    * [TacticalUI Kill Counter](https://steamcommunity.com/sharedfiles/filedetails/?id=749138678)
    * [Yet another F1](https://steamcommunity.com/sharedfiles/filedetails/?id=934236622)

    In addition, we have a [[community-maintained list of mods and their compatibility|Mod-compatibility-(community-maintained)]].

    Note that these mods are already integrated into LW2 [WOTC]:

    * Detailed Soldier Lists
    * New Promotion Screen By Default
    * LW2: View Infiltrating Squad
    * LW2 Information Display
    * Show Infiltration percentage in Squad Select

 7. Start a fresh campaign and disable Lost and Abandoned. Do not try iron man!

 8. If you want to test play with the Chosen active, change the value of `ACTIVATE_CHOSEN` in the mod's _Config/XComLW_Overhaul.ini_ file to `true`.

    If you already have a campaign running without the Chosen activated *and* you have already completed your first Liberation 2 mission, then you can activate the Chosen with the console command `ActivateChosen`. This won't work unless you also enable the config var just mentioned.

 9. Make sure auto saving is enabled. It will make it easier to get a save file that you can attach to a bug report.


Finally, have fun!

*Note* You can find previous versions of the mod [here](https://www.dropbox.com/sh/nifccwxoz2eh1zh/AAA4EFRxisF-gjvMA9bCE27Wa?dl=0).

## Reporting issues

You will encounter problems in the game. [There are known ones already](https://github.com/long-war-2/lwotc/issues). If you would like to report an issue, please follow these steps:

 1. If you're having problems starting the game, try clearing your config directory (_Documents\My Games\XCOM2 War of the Chosen\XComGame\Config_) and moving your _profile.bin_ file out of the _SaveData_ directory (which is next to the _Config_ folder)

 2. Check out the [Troubleshooting guide](https://docs.google.com/document/d/1EEZqmzCQQoprh3sDFZQZyiuyRE8I_lsA7Z8pHTSRuzU/edit) for more advice.

 3. [Create an issue](https://github.com/long-war-2/lwotc/issues) in this GitHub repository if you're still having issues.

 4. Attach a zipped save file that replicates the problem if possible. If you have an autosave, please load it and then save it explicitly with an meaningful name.

 5. Provide as much information as you can, including what other mods you have enabled, the steps that reproduce the problem, what the impact of the problem is, and so on.
