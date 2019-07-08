If you would like to play test Long War 2 [WOTC], first: thank you! It's much appreciated.

The game needs a lot of play testing to discover issues that appear later in a campaign than just within the first month. We also need to find out how it interacts with the new WOTC features, like the Chosen. We're particularly interested in game-breaking bugs or major balance issues.

**Note** There is a hot patch for alpha 5, 1.6.0-alpha-5.1, that fixes a bug with psi operatives gaining promotions only very, very slowly.

To get up and running, just follow these instructions:

 1. Download the [mod package](https://github.com/long-war-2/lwotc/releases/tag/v1.6.0-alpha-5) for the current version — 1.6.0 alpha 5.1. You can find the link to the zip at the bottom of the page.

 2. Unpack the Zip archive to your `Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods` directory (just create the 'Mods' directory if it doesn't already exist)

    **Note** Remove any `LongWarOfTheChosen` or `X2WOTCCommunityHighlander` directory from the Mods folder before unpacking the distribution. The community highlander that comes in the LW2 [WOTC] alpha distribution is compatible with the published 1.18.2 highlander version, but not other custom/patched versions of it (like the one used for the Covert Infiltration mod).

 3. Unsubscribe from X2WOTCCommunityHighlander if you're subscribed to it

 4. Start the game with the _Long War 2 [WOTC]_ and _X2WOTCCommunityHighlander_ mods selected.

    Avoid these mods as they seem to cause crashes when launching some missions in LW2 [WOTC]:

    * Missing Packages Fix + Resources
    * Missing Packages Fix - Parcels and Maps Edition

    We strongly recommend you subscribe to and enable these mods:

    * ~~[\[WOTC\] New Promotion Screen By Default](https://steamcommunity.com/sharedfiles/filedetails/?id=1124609091)~~ **Edit** This is now integrated into LW2 [WOTC]
    * [\[WOTC\] Stats on New Promotion Screen](https://steamcommunity.com/sharedfiles/filedetails/?id=1716973380)
    * [\[WotC\] Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=667104300) - provides a "Mod Settings" button on the XCOM 2 options menu that gives you access to configuration settings for various mods, including robojumper's Squad Select

    You can use the [Extended Information!](https://steamcommunity.com/sharedfiles/filedetails/?id=1183444470) mod, but you will need to follow these steps to do so:

    * Edit the LW2 [WOTC] config file _XComPerfectInformation.ini_ and change the `ENABLE_PERFECT_INFORMATION` entry to `false`
    * Open the mod settings for Extended Information and *disable* anything related to Aim Assist

    These quality of life mods seem to work OK with LW2 [WOTC] if you want to use them:
    
    * [\[WOTC\] Additional Icons](https://steamcommunity.com/sharedfiles/filedetails/?id=1127409511)
    * [Free Camera Rotation](https://steamcommunity.com/sharedfiles/filedetails/?id=616359783) (although it overrides the left alt key by default)
    * [Evac All - WOTC](https://steamcommunity.com/sharedfiles/filedetails/?id=1126395106)
    * [Gotcha Again](https://steamcommunity.com/sharedfiles/filedetails/?id=1124288875)
    * [TacticalUI Kill Counter](https://steamcommunity.com/sharedfiles/filedetails/?id=749138678)
    * [Yet another F1](https://steamcommunity.com/sharedfiles/filedetails/?id=934236622)

    In addition, we have a [[community-maintained list of mods and their compatibility|Mod-compatibility-(community-maintained)]].

    Note that these mods are already integrated into LW2 [WOTC]:

    * robojumper's Squad Select
    * Detailed Soldier Lists
    * New Promotion Screen By Default
    * LW2: View Infiltrating Squad
    * LW2 Information Display

 5. Start a fresh campaign with alpha 5 and disable Lost and Abandoned. Do not try iron man!

 6. If you want to test play with the Chosen active, change the value of `ACTIVATE_CHOSEN` in the mod's _Config/XComLW_Overhaul.ini_ file to `true`.

    If you already have a campaign running without the Chosen activated *and* you have already completed your first Liberation 2 mission, then you can activate the Chosen with the console command `ActivateChosen`. This won't work unless you also enable the config var just mentioned.

 7. Make sure auto saving is enabled. It will make it easier to get a save file that you can attach to a bug report.

Some behaviour, like overwatch, is the same as vanilla WOTC rather than Long War 2. That will probably change in the future, but don't be surprised at seeing vanilla-like behaviour in some scenarios. To change that overwatch behaviour back to the original game, you can use the [Revert Overwatch Rules](https://steamcommunity.com/sharedfiles/filedetails/?id=1127539414) mod.

Finally, have fun!

*Note* You can find previous versions of the mod [here](https://www.dropbox.com/sh/nifccwxoz2eh1zh/AAA4EFRxisF-gjvMA9bCE27Wa?dl=0).

## Reporting issues

You will encounter problems in the game. [There are known ones already](https://github.com/long-war-2/lwotc/issues). If you would like to report an issue, please follow these steps:

 1. If you're having problems starting the game, try clearing your config directory (_Documents\My Games\XCOM2 War of the Chosen\XComGame\Config_) and moving your _profile.bin_ file out of the _SaveData_ directory (which is next to the _Config_ folder)

 2. [Create an issue](https://github.com/long-war-2/lwotc/issues) in this GitHub repository if you're still having issues.

 3. Attach a zipped save file that replicates the problem if possible. If you have an autosave, please load it and then save it explicitly with an meaningful name.

 4. Provide as much information as you can, including what other mods you have enabled, the steps that reproduce the problem, what the impact of the problem is, and so on.
