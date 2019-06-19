If you would like to play test Long War 2 [WOTC], first: thank you! It's much appreciated.

The game needs a lot of play testing to discover issues that appear later in a campaign than just within the first month. We also need to find out how it interacts with the new WOTC features, like the Chosen. We're particularly interested in game-breaking bugs or major balance issues.

To get up and running, just follow these instructions:

 1. Download the [mod package](https://www.dropbox.com/s/rrqebpn9g916hxc/LongWar2_WOTC-1.6-alpha-4.zip?dl=0) for the current version — 1.6.0 alpha 4 — from Dropbox.

 2. Unpack the Zip archive to your `Steam\steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods` directory (just create the 'Mods' directory if it doesn't already exist)

    **Note** Remove any `LongWarOfTheChosen` or `X2WOTCCommunityHighlander` directory from the Mods folder before unpacking the distribution. The community highlander that comes in the LW2 [WOTC] alpha distribution is compatible with the published 1.18.2 highlander version, but not other custom/patched versions of it (like the one used for the Covert Infiltration mod).

 3. Unsubscribe from X2WOTCCommunityHighlander if you're subscribed to it

 4. Start the game with the _Long War 2 [WOTC]_ and _X2WOTCCommunityHighlander_ mods selected.

    Avoid these mods as they seem to cause crashes when launching some missions in LW2 [WOTC]:

    * Missing Packages Fix + Resources
    * Missing Packages Fix - Parcels and Maps Edition

    We strongly recommend you subscribe to and enable these mods:

    * ~~[\[WOTC\] New Promotion Screen By Default](https://steamcommunity.com/sharedfiles/filedetails/?id=1124609091)~~ **Edit** This doesn't work on the end of mission screen at the moment, so it probably shouldn't be used right now
    * [\[WotC\] Mod Config Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=667104300) - provides a "Mod Settings" button on the XCOM 2 options menu that gives you access to configuration settings for various mods, including robojumper's Squad Select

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

 5. If you already have a LW2 [WOTC] campaign up and running, you can continue with that.

    Otherwise, start a fresh campaign and disable Lost and Abandoned. Do not try iron man!

 6. If you want to test play with the Chosen active, change the value of `ACTIVATE_CHOSEN` in the mod's _Config/XComLW_Overhaul.ini_ file to `true`.

    If you already have a campaign running without the Chosen activated *and* you have already completed your first Liberation 2 mission, then you can activate the Chosen with the console command `ActivateChosen`. This won't work unless you also enable the config var just mentioned.

 7. Make sure auto saving is enabled. It will make it easier to get a save file that you can attach to a bug report.

 8. You can try enabling red fog. All the other other gameplay settings are ignored, including the graze band (which doesn't exist in the current version).

Some behaviour, like overwatch, is the same as vanilla WOTC rather than Long War 2. That will probably change in the future, but don't be surprised at seeing vanilla-like behaviour in some scenarios.

Finally, have fun!

*Note* You can find previous versions of the mod [here](https://www.dropbox.com/sh/nifccwxoz2eh1zh/AAA4EFRxisF-gjvMA9bCE27Wa?dl=0).

## Reporting issues

You will encounter problems in the game. [There are known ones already](https://github.com/long-war-2/lwotc/issues). If you would like to report an issue, please follow these steps:

 1. [Create an issue](https://github.com/long-war-2/lwotc/issues) in this GitHub repository

 2. Attach a zipped save file that replicates the problem if possible

 3. Provide as much information as you can, including what other mods you have enabled, the steps that reproduce the problem, what the impact of the problem is, and so on.
