**This is a community-maintained list of mods and how they interact with Long War of the Chosen.**

## If you won´t read anything else, READ THIS:

* **_Mods created for the original Long War 2 will not be compatible unless they are also compatible with WoTC. There is no point in listing all of them as incompatible so we'll focus on the the ones that work. If an LW2 mod is not listed as compatible it is safe to assume that it will not work._**
* **_Strategy Overhaul: Covert Infiltration is not compatible. Full stop._**
* **_Check out the [Alternative Mod Launcher](https://www.reddit.com/r/xcom2mods/comments/7joq13/alternative_mod_launcher/) and stay updated by joining the [discord](https://discord.gg/tBcQ97j). It is a much better resource than the default launcher._**
* **Rule of thumb for modding LWOTC (and XCOM 2 in general). Read. The. Description.** Read each mod’s descriptions and comment section thoroughly, there are quite a few abandoned mods and it is worth a few minutes to avoid hours of frustration when you are twenty hours into your campaign and you get an unsolvable CTD. Only ask questions related to a mod when you can´t find the info there.
* ***Join the #modcompatibility conversation on the [LWotC Discord](https://discord.gg/YvgQTmj) to get the latest updates and #lwotc-modding conversation to discuss particular issues with LWOTC-specific mod creation.***
* For general modding installation and know-how, there is a pretty detailed wiki on Reddit (https://www.reddit.com/r/xcom2mods/wiki/index#wiki_testing_.26amp.3B_debugging.). Reccomended reading: 
* https://www.reddit.com//r/xcom2mods/wiki/mod_troubleshooting - your first stop in the case of crashes, things not working, etc.
* https://www.reddit.com/r/xcom2mods/wiki/index/dlcrunorder How to make a mod´s scripts load before LWOTC
* Also reccomended to look at Robojumper´s blog. Particularly the black magic XCOM 2´s Load Order is: https://robojumper.github.io/too-real/load-order/

## Modding LWotC Tips:
* Only mods compatible with WotC can possibly be compatible. If it isn't compatible with WotC it will not work with LWotC. This doesn't mean that vanilla or LW2 specific mods are automatically incompatible, but you do need to test anything not specifically noted as compatible and many will not be.
* Install [Remove Missing Mods for WotC](https://steamcommunity.com/sharedfiles/filedetails/?id=1127050498) and use it if you need to remove a conflicting mod. There is no 100% guarantee that it will prevent save corruption, but it should allow you to continue testing.
* Nearly all cosmetic mods and voice packs made for WotC will work out-of-the-box, unless they also add other content such as missions, characters, etc. A way to check this is in the file contents: if the mod contains only an XComContent.ini besides XcomGame, XCOMEngine, and XComEditor.ini (1kb each), it´s likely safe. 
* War of the Chosen was released on August 29th, 2017 if a mod has not been updated since that date, and it is not specifically identified in the description or comments as “works with WotC” it is a safe bet that that mod will not be compatible.
* Remember that even mods compatible with LWotC can, and do, conflict with each other. So don't assume that just because you are having issues with a mod that LWotC is to blame.
* The Alternative Mod Laucher sometimes shows "Conflict found for 'X2Action_MoveClimbWall'" and this ClimbWall override is a method that several mods (ABA, MOCX, WWL, ...) use to enable wall climbing animations for units that previously didn't have any. All those mods do exactly the same thing here, so it's not a conflict, it's just redundancy. You can safely ignore it. [From DerBK's Super FAQ](https://steamcommunity.com/sharedfiles/filedetails/?id=1126623381).
* Mods requiring any of the following mods don´t need them if you are running LWOTC - just ignore the missing dependency warnings in AML as the LWOTC files  will perform exactly the same function.
  * Long War Alien Pack
  * Long War Hero Perk Pack
  * Long War Laser Pack
  * Long War Leader Pack
  * Long War Perk Pack
  * Long War SMG Pack
  * Long War Toolbox
  * LW2 Information Display
  * LW2: View Infiltrating Squad


## Mods Required by LWotC:

Subscribe to all the mods in [this Steam Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=1921971985) of required mods before starting your first campaign.

## Suggested Mods from the LWOTC Team

* [WOTC] Stats on New Promotion Screen
* [WOTC] Additional Icons (_**Alternatively:**_ [WOTC] Unit Flag Extended)
* Evac All - WOTC 
* Gotcha Again
* TacticalUI Kill Counter  (_**Alternatively:**_ [WOTC] Tactical UI Kill Counter Redux)
* Yet Another F1 (and optional addons)

You can easily install these mods by subscribing to [this Steam Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=1878558598)

### UI addons to the above
* [WOTC] YAF1 Autopsy Required Extension (Yet Another F1)
* [WOTC] Core Collection Meta Mod. Adds general bugfixes to the following mods (which do work with LWOTC): 
  * Overwatch All/Others WotC
  * (WOTC) UI Mod for Defense/Mobility/Psi
  * WOTC - Extended Information! - To run this mod, open the mod config menu settings for Extended Information and *disable* anything related to Aim Assist
  * Turrets Are Cover [WOTC]
  * [WOTC] Peek From Concealment
  * [WotC] Peek From Concealment UI Fix

## Mods whose functionality is integrated into LWotC, or duplicated by LWotC. 

**_Don't install these mods, either vanilla or WotC versions_:**

* [WOTC] Perfect Information
* Better Laboratory
* BleedOutMod
* Detailed Soldier Lists
* Dragonpunk: Second Wave Plus
* EU Aim Rolls
* Increased Cover Bonus (WotC)
* Long War 2
* Long War Alien Pack
* Long War Hero Perk Pack
* Long War Laser Pack
* Long War Leader Pack
* Long War Perk Pack
* Long War SMG Pack
* Long War Toolbox
* LW2 Information Display
* LW2: View Infiltrating Squad
* Show Defense in Armory
* Show Infiltration percentage in Squad Select
* Simple Red Fog
* Skulljack Feedback Fix
* Panic Mod WOTC
* Realistic Panic Behavior
* SWR Hidden Potential , and ANYTHING ADDING HIDDEN POTENTIAL
* SWR Not Created Equal, and ANYTHING ADDING NCE
* Working Scientists
* [WOTC] New Promotion Screen By Default
* [WOTC] Tempest Combat
* [WOTC] Supreme Focus 
* [WOTC] Skillful Skirmishing 
* [WOTC] Not Enough Skirmishing 
* Templar Reflect on Parry 
* [WOTC] Hero Classes Rebalance 
* [WoTC] Long war Hero Perk pack 
* Ammo and Vest Slots [WOTC]
* [WOTC] Fair Lost Targeting
* Musashi´s Tactical UI mod - Unresolved hard crash when equipping pistol slots in Faction Hero classes. 
* [WotC] Revival Protocol Fixes
* Strategy Overhaul: Covert Infiltration
* [WOTC] Prototype Armoury
* Complicated Red Fog
* Multiple Sitreps Guarenteed 2.0
* Yellow Alert
* [WOTC] Squad Manager
* [WOTC] Squad Based Roster (BETA)


LWOTC has a particular provision for not overriding mod classes added by other mods from the base game - the above trick can be used to have other mods load instead of LWOTC´s version (e.g. Detailed Soldier Lists), but **_be careful! This is not guaranteed to work without issues._**. Those mods were integrated for a reason rather than just making LWOTC dependent on them. 

## UI mods lists which can be used with LWOTC 
### Additional UI addons which seem compatible (bingo12345, 24.11.25)
these are relatively new UI mods as of 2024. they can be listed already in other places. use **'[WOTC] Core Collection Meta Mod.'** for preventing potential bug. check detail of mod description. you may not need them all.
* [WOTC] Detailed Soldier Lists Redux
* [WOTC] Extended Personnel Info Redux
* [WOTC] Gotcha Again Redux - don't use it with [WOTC Gotcha Again](https://steamcommunity.com/sharedfiles/filedetails/?id=1124288875)
, [Peek From Concealment ](https://steamcommunity.com/sharedfiles/filedetails/?id=1123555539)and its [UI Fix ](https://steamcommunity.com/sharedfiles/filedetails/?id=1136981000)and [MissClick Protection ](https://steamcommunity.com/sharedfiles/filedetails/?id=2480522533). it's not simple UI mod. it's changing game a little bit. use [WOTC Gotcha Again](https://steamcommunity.com/sharedfiles/filedetails/?id=1124288875) if you don't want concealment change about cover.
* [WOTC] Quick Soldier Info
* [WOTC] Soldier Info Redux
* [WOTC] Tactical UI Kill Counter Redux - don't use it with 'TacticalUI Kill Counter'
* [WOTC] Unit Flag Extended - (Alternatively: '[WOTC] Additional Icons'), don't use them both.


### UI addons which seem compatible (Knight of NSFW, 21.04.04)
* [WotC] Armory Camera Tweak
* [WOTC] Better Armory Item Stats
* [WotC] Better Grappling!
* [WotC] Bond To Header
* [WOTC] Color Your Techs
* [WOTC] Coloured PCS Icon
* [WOTC] Extended Personnel Info
* [WOTC] Free Reload Anytime
* [WOTC] More Target Icons 2020
* [WOTC] New Target Icons
* [WotC] No Drop Down Lists With Controller Support
* [WOTC] Passive Icons Core Collection Edition
* [WOTC] Show All Class Counts _**or**_ WotC: Show GTS Class Counts
* [WotC] UI - Colored Ammo Bar
* [WotC] UI - Colored Weapon Tiers
* [WotC+Classic] Reliable Smoke
* Blackmarket Usage
* Show More Buff Details
* WotC: Color Coded Bonds
* [WOTC] Unlimited Ability Icons - Need special handling, check the mod discussions. It might be usable but you need to test it with your load order
## Map Mod Compatibility:

**_Some map mods are just not stable with LWotC. If a map mod has been abandoned or is no longer under development it is unlikely that it will ever be made compatible. Out of the box even vanilla maps have weird LOS issues, so there is no quesiton that modded maps can have edge cases that make LOS work in unpredictable ways. This is not an issue with LWotC. Use at your own risk_**

These mods are potentially compatible provided specific steps are taken - but this only covers game stability, no objective spawning, etc. So _**expect bugs.**_ 

* Maps by Vozati [WotC Edition]; no hard crashes as-is    
* [WOTC] Waterfowl's Map Pack; no hard crashes as-is         
* Even More Maps! [WOTC]; no hard crashes as-is     
* Missing Packages Fix - Parcels and Maps Edition; For this one, you´ll need to replace some files (thanks to RustyDios for providing the fix):
  * https://steamcommunity.com/workshop/filedetails/discussion/1140305914/2641874742501027600/.
* Doctor Mandarbs Map-Pack (WotC); For this one, you´ll need to replace some files (again, thanks to RustyDios):
  *  https://discord.com/channels/590853492084572170/590853874760417302/786723203463774208
  * https://steamcommunity.com/workshop/filedetails/discussion/1140305914/2641874742501027600/.  
* Doctor Mandarbs Map-Pack (TLE); no hard crashes as-is     
* Operations Unknown: An XCOM 2 Map Mod [WOTC]; no hard crashes as-is    
* Eclipsezr's Map Pack runs with LWOTC but the maps themselves are quite buggy - it´s not recommended to run it with LWOTC due to this. 

**_Eclipsezr is rebuilding his maps and releasing them individually. They are worth a shot if you are interested in his work._**

TL;DR Don't run map mods with LWotC unless you really know what you are doing **_and_** are willing to deal with bugs coming your way. 

## Mods that are designed to work with LWOTC:

**Mods from [Kiruka](https://steamcommunity.com/id/kiruka/myworkshopfiles/?appid=268500):**

* Playable Aliens and MEC Troopers ports to LWOTC (these do not require the original versions)
* Shadow Ops Classes for LWOTC: Full LWOTC integration of Shadow Ops Classes for LW2.
* Buildable Units for LWOTC - this will be required for some functionality of Mod Jam such as Advent Psiops or Celatid Turret buildable version, but otherwise is not required for the base enemy/item compatibility.  
* Mod Jam: A pretty intensive compatibility patch for several WOTC mods. Designed to be modular in mind but there is some interplay between the mods it makes compatible. **_READ. THE. DESCRIPTION. AND. DISCUSSIONS_**. Easiest way to run Mod Jam is to subscribe to Sgt. Hobo´s collection (Arubiano in the LWOTC discord) which includes all requirements for Mod Jam (https://steamcommunity.com/sharedfiles/filedetails/?id=2299170518&searchtext=mod+jam). Mods are still being added to Mod Jam and Kiruka has no brakes so this list is by no means complete: check the Workshop page for details
  * [WOTC] Bayonets by Iridar
  * [WOTC] Iridar's SPARK Arsenal 3.0. Ballistic Shields, Bitterfrost Protocol, Chemthrower Abilities, Immolator Overhaul and Rocket Launchers all add their features as SPARK gear. 
  * [WOTC] Iridar's Underbarrel Attachments
  * [WOTC] Rocket Launchers 2.0 -_**THIS MOD WILL REQUIRE YOU TO DISABLE LWOTC´S ABILITY ICON COSTS OR FLECHE WILL MAKE YOUR GAME CRASH. WARNING ISSUED. **_
    * Disable LWOTC´s integrated ability color HUD in LWOverhaul.ini and select "Use Base Game Ability Hud" in the in game options:
`[LW_Overhaul.LWTemplateMods]`
`USE_ACTION_ICON_COLORS=FALSE`
    * Note that as per Beta 4.0 and subsequent Dev builds, there are attempts at fixing this bug. See the LWOTC modding discord for details. 
  * [WoTC]ADVENT Sniper. Interacts with SPARK Arsenal (Snipers are the requirement for one of the items, Sabot Ammo)
  * [WoTC]ADVENT Duelist
  * [WOTC] Advent Psi Ops
  * [WoTC] Pathfinders. Interacts with Additional Ammo Types.
  * Additional Ammo Types
  * Immolator + Chemthrower Abilities
  * [WOTC] Immolator Overhaul
  * Bitterfrost Protocol (Note: this one's changes in particular are very reliant on Advent Cryo Priest Standalone. Be sure to run them together. A Better DLC can be used instead of Advent Cryo Priest Standalone if you want.)
  * [WOTC] System Infiltration 2.2
  * [WOTC] Spart's Standalone Sawed-Off Shotgun
  * [WOTC] Celatid Alien
  * [WOTC] Jet Packs
  * Jump Jets
  * True Primary Secondaries [BETA]
  * [WOTC] Dual Wielded Pistols 2.0
  * Dual Wield Melee
  * [WOTC] Bio Division 2.0
  * Ability To Slot Reassignment
  * Additional Vest Types (Note: you'll also need [WOTC] Bstar's Perk Pack for abilities.)
  * [WOTC] Corrosive Rounds
  * Explosives Destroy Corpses: while the base feature of explosives destroying corpses is LWOTC native, this is needed for Mod Jam added enemies to also be affected by it. 
  * XCOM Psionics Overhaul V3 (Note: you'll also need Mitzruti's Perk Pack, its DLC Extension, [WOTC] More Psi Abilities and [WOTC] Stormrider Class to complete the Psion Tree. The Stormrider's class itself can be disabled if you don't want to use it.)
  * [WotC] EU Psi Armor
  * SPARK Launchers Redux
  * Advent Cryo Priest Standalone (Note: this one's changes in particular are very reliant on Bitterfrost Protocol. Be sure to run them together.)
  * [WOTC] Iridar's LW2 Laser and Coil Weapons - Assets (Note: you do not need to sub to any of the mentioned requirements in that mod's description that you didn't already have before. Mod Jam handles the creating and editing of the templates.)
  * [WOTC] Playable Titan Armor
  * [WoTC] Custodian Pack (Note: you'll also need Mitzruti's Perk Pack, its DLC Extension, [WOTC] Extended Perk Pack and [WOTC] Shadow Ops Perk Pack for abilities. You can disable the Shadow Ops classes if you don't want to use them, or get my LWOTC version if you do want to use them.)
  * [WOTC] Iridar's Autopistol Overhaul
  * [WOTC] Gun Raise Animation
  * [WoTC] Purge Priests (Note: you'll also need [WOTC] Extended Perk Pack and a recent Dev Build of Long War of the Chosen for abilities.)
  * Scouting Protocol WOTC
  * ADVENT Warlock - WotC (Note: you'll also need Mitzruti's Perk Pack for abilities.)
  * Flame Viper - WotC
  * [WOTC] Ballistic shields - Note that this will add another set of shields to your game; they are different than the ones Templars use from Beta 4 onwards. SPARK Arsenal relies on this to add SPARK shields, but can be used without. 
  * [WoTC] Muton Harriers (Note: you'll also need Additional Ammo Types for an inventory image.)
  * [WOTC] Advent Medic (Note: you'll also need [WOTC] Extended Perk Pack and [WOTC] Shadow Ops Perk Pack for abilities.)
  * [WotC] Gene Mods (Note: you'll also need Mitzruti's Perk Pack, [WOTC] Shadow Ops Perk Pack, [WOTC]Bstar's Perk Pack, Flame Viper - WotC, [WOTC] Celatid Alien, and [WOTC] Bio Division 2.0 for more Gene Mods, abilities, corpses and autopsies.)

**InterventoR has made a ton of patches for other class and enemy mods to work with LWOTC. The Class changes are recommended to be run as a whole but the enemy mod and gear patches can run standalone. Overwrite the parent mod folders with those from the BT Mod Collection**
https://drive.google.com/drive/folders/1kMBb1uc4T_r2axK5af-5YNoW1Ut8pYdM

The main 3 files are ClassPool Redux (integrates a lot of classes in the LWOTC ecosystem), Expanded Enemies Redux (ditto for enemy mods, mostly fully modular) and Raider Factions Redux (integrates 4th faction raider teams like RealityMachina´s Marauders, PumaTheGreat´s GOP operatives or SCP MTFs etc.)
* Running Faction Anchor and Ai to AI activations is reccomended, but not required. 

## Mods that are undergoing some testing and/or require some manual changes to work with LWotC

_Stay updated on progress by checking the #modcompatibility and #lwotc-modding channels of the [LWotC Discord](https://discord.gg/7Q7YkB9)_

_There are three types of mods listed below:_

_1. Mods that are mostly compatible but might require some ini edits, or patches to function properly_. Most Voice packs and Cosmetic/Soldier customization mod fall here, barring issues with the models themselves. You might need to add WOTC soldier classes to the Xcom Content.ini files in that mod. 
* Dedicated Pistol Slot 2.0: To use this, the integrated Pistol Slot in LWOTC has to be disabled by the following .ini edit: 
  * DISABLE_LW_PISTOL_SLOT = True in XcomLWOverhaul.ini
_2. Mods that work but have minor issues that would need to be fixed by the original mod author (or caretaker) but are playable in their current state._

_3. Mods that are not compatible yet or are actively being tested and tweaked by the community_

 * WOTC Cost-Based Ability Colours - mod functions, but causes some icons to be blank. Note: LW2 includes a similar functionality that conflicts with this mod. Open the Options > Abilities menu and check the "Use Base-Game Tactical Ability HUD" box, so that this mod's icons can work. Also note that this mod is often sited as the cause of the "Geoscape Lag" bug. So use at your own risk (Clibanarius edit: Changed XcomLW_Overhaul.ini's USE_ACTION_ICON_COLORS to FALSE and now black icons are gone and CBAC looks fine.)

 * Grimy's loot mod (WOTC) - item spawn rate not working as intended. Only will drop conventional-grade weapons by default right now. _Note: spawn rate can be adjusted in config file_
 * Quicker Start - Correctly skips Gatecrasher, but soldiers will not be awarded XP
 * Drone Reveal Animation - Activation effects remain suspended in the air after the drone goes through the animation
 * Don't unequip - It seems to work sometime, but soldiers still unequip in a few occasions.
 * [WotC] I am the commander here - You need to turn on the 'xLWOTC' option in *workshop\content\68500\1129770962\Config\XComImTheCommanderHere.ini*.
 * WOTC Idle Suppression - technically mod functions as intended, but LW2 generally has a higher # of actors on screen at any one time, so the mod drains system resources very quickly.
 * Allies Unknown - As it adds a new faction on the map, but for some reason it causes the game performance in battle to go down considerably. _Note: This was the case in LW2 as well, it is unlikely to be corrected_
18.04.2021, Knight of NSFW: I have noticed this happens only with specific Resistance Orders (e.g. Alien Defector, Xenomedicine). Bigger issue is that it offers free resistance operations at no cost (since there is no tied Chosen for an ambush)
    * Allies Unknown Species Mod: Asari
    * Allies Unknown Species Mod: Krogans
    * Allies Unknown Species Mod: Quarians
    * Allies Unknown Species Mod: Rogue ADVENT Hybrids
    * Allies Unknown Species Mod: Salarians
    * Allies Unknown Species Mod: Turians
    * Allies Unknown Species Mod: Twi'leks
    * Allies Unknown Species(?) Mod: HK-Series Droids
    * Allies Unknown: War or the Chosen Edition
* Chimera Perk Pack and Classes - _"(May work if you actively splice CPP abilities and/or disable CPP Long War scripts)"_ 


## Musashi's RPG Overhaul

There appear to be incompatibilities due to the integration of New Promotion Screen By Default (NPSBD) and [WOTC] Detailed Soldier Lists (DSL) into both mods. A switch has been added to prevent the conflict with NPSBD but it doesn't address the GeoScape lag issue._If you have experience running RPGO and LWotC together please post it here (deaconivory 2021.12.16)_

**_Update 2022.03.27: A new mod has been released that works to resolve incompatibilities between LWotC and RPGO. [RPGO & LWOTC - Compatibility and Balance Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=2774354113)

## Strategy Overhaul: Covert Infiltration

 This mod and its bridges are not compatible. Full stop.

## LWotC Incompatible Mods:
* Sensor Fences - HARD CRASH AFTER MISSION END IF A FENCE IS BROKEN. USE AT YOUR OWN RISK. 
* Additional Mission Types Redux: missions are not set up for LWOTC interaction. 
* [WOTC] Dedicated Pistol Slot: use the 2.0 version and read  the notes above. 
* [WOTC] LW2 Primary Secondaries - use True Primary Secondaries instead. 
* Primary Secondaries - idem.
* ANYTHING involving breakthroughs (they are disabled in LWOTC)
* After max level advancement - has issues with soldiers at rank 8. 
* Playable XCOM 2 Aliens (added 2019.09.27) - use Kiruka´s version. 
* Sabotage Covert Action Rebalance    - LWOTC already does this. 
* Covert Action Missions - it will cause your soldiers to be stuck in the limbo if you miss the infiltration timer, as they are not set  up for LWOTC. Adding these to the Quick Launch list (XComLW_InfiltrationSettings.ini). Note all these missions can break LWOTC economy hard since they won´t be regulated by the Alien Activity system. Use at own discretion. 
* Rising Tides: The Program - Seems to cause a CTD when launching a new mission from the globe map.

`[LW_Overhaul.XComGameState_LWSquadManager]`

`+NonInfiltrationMissions="missionname"`
* Any mod adding classes is likely "compatible" but won´t be set up for LWOTC so performance can be inconsistent. Your mileage may vary. 

## LWotC Compatible Mods: 

_If a mod is on this list someone has tested it with LWotC and is confident enough to claim that they are compatible. Nothing in modding can ever be 100% accurate for every circumstance and load order, but installing these mods is probably a safe bet. (updated 2019/12/30 - Deacon Ivory)_ 

**_(2021.12.16 Deacon Ivory) Note: The last time I checked this list was 2 years ago, so I have no knowledge of where these mods stand now. So, instead of relying on very old information the best option is to use the collections from current LWotC players:_**

[Der Ava's Mod Jam Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=2655471732)

[p51douglas LWotC Collection](https://steamcommunity.com/workshop/filedetails/?id=2057088483)

[Venator's LWOTC Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=1924996470)

[Kaen's LWOTC Modlist - Long War of the Chosen](https://steamcommunity.com/sharedfiles/filedetails/?id=2589321259)

[Kaen's LWOTC Mod Jam MEGAPACK (Long War of the Chosen, Modjam)](https://steamcommunity.com/sharedfiles/filedetails/?id=2612759047)

[Sgt Hobo's QOL Collection for LWOTC](https://steamcommunity.com/sharedfiles/filedetails/?id=2367591059)

[Illogical's LWOTC BASICS](https://steamcommunity.com/sharedfiles/filedetails/?id=2575668678)

**We'll leave these up, but the collections above are a much better resource.**




* (AL) APEX LEGENDS: Wraith [WOTC]                                                                                              
* (WOTC) Zip Mode Combat Protocol Camera Fix
* (WOTC+TLP) Plasma Fan Fire Fix
* [WOTC] Additional Icons
* [WOTC] Additional Soldier Console Commands
* [WOTC] Advent Flashlights                                                                
* [WotC] Armory Camera Tweak                                                                       
* [WOTC] Better Repeater                                                                                      
* [WotC] Bond To Header                          
* [WOTC] Cinematic Rapid Fire (and other abilities)
* [WOTC] Civilians Revamped
* [WOTC] Extended Perk Pack
* [WOTC] Extended Personnel Info
* [WOTC] Facility Clearing UI Indicator Fix                                                    
* [WOTC] Faster Reload Animations
* [WOTC] Free Reload Anytime                                                                       
* [WOTC] Gene Mods
* [WotC] Get A Rifle Grip! - Animation Fix                                                         
* [WOTC] Gotcha Again
* [WOTC] Hand to Hand Abilities
* [WOTC] Helmet Glass Fix Complete Edition                                                         
* [WOTC] Hours Instead of Days
* [WOTC] Instant Loot                                
* [WOTC] Invisible Parts For Hero Units                                                            
* [WOTC] Iridar's Weapon Skin Replacer
* [WOTC] Less Overwatch Lock Ups!                                                                  
* [WOTC] LifetimeStats
* [WOTC] Loot Mind Control
* [WOTC] Mechatronic Warfare: Total SPARK Overhaul - Note some conflicts with Mod Jam                                            
* [WOTC] Military Camouflage Patterns
* [WOTC] Modify Continent Bonus                                                                    
* [WOTC] New Target Icons                                                                          
* [WOTC] Numeric Health Display
* [WOTC] Passive Icons
* [WOTC] Peek From Concealment
* [WOTC] Peek From Concealment UI Fix                                                              
* [WOTC] Quick Soldier Info
* [WOTC] Random Soldier Info Mod                                                                   
* [WotC] Resident Evil: Hunk's Outfit                                                              
* [WotC] Resistance Firearms - Assets                                                              
* [WotC] Resistance Firearms - Attachments                                                         
* [WotC] Resistance Firearms - Main Module                                                         
* [WOTC] Robotic Spectre                                              
* [WOTC] Shadow Ops Perk Pack
* [WOTC] Stats on New Promotion Screen                                                             
* [WOTC] Titanfall Sparks                                                                          
* [WOTC] TLP Conventional Weapons with Vanilla Attachments        - note these won´t be balanced for LWOTC!                                  
* [WOTC] TLP Magnetic Weapons with Laser Attachments  - note these won´t be balanced for LWOTC!                                              
* [WOTC] TLP Plasma Weapons with Visual Attachments  - note these won´t be balanced for LWOTC!                                               
* [WOTC] TLP Tier Replacer with Visual Upgrades - note these won´t be balanced for LWOTC!                                                   
* [WOTC] Weapon Skin Replacer Configuration                                                        
* [WOTC] XCom Scamper
* [WotC][LWotC] Global Weapon Stat Changer
* [WotC+Classic] Reliable Smoke
* [WOTC+Classic] TacticalUI KillCounter
* [WOTC+TLP] Remove Rizzo
* Add Part Names
* Ammo Pocket Fix
* Better Debug Camera (Unofficial WOTC Version)
* Black Market Usage
* Bondmates with More Benefits - note this will cause your Phantom and Shadow soldiers to break concealment if they fire upon enemies attacking bondmates. 
* Buildable Geths
* Cannon Animation Redux
* Clean Camera Angles Fix      
* Clean Cinematic
* Commander's Choice [WOTC & Vanilla] - don´t promote soldiers from the post-mission menu. 
* Cosmetic Katana Pack
* Cost Based Ability Colors - Requires editing LWotC's XComLW_Overhaul.ini. Set USE_ACTION_ICON_COLORS=FALSE
* Custom Soldiers Evac Zone Fix
* DFHP_WOTC
* Disable any class
* Disable More VO
* Drone Reveal Animation
* Evac All WotC
* Extract Corpses WOTC - This unbalances the game, HARD. 
* Flamer mod 2
* Gravely Wounded Scars
* Grey Smoke Grenade
* Grim Style Armor
* Grimy's Loot Mod WOTC - Use InterventoR´s patches listed above. 
* Hack Plus - WOTC
* Hush Little Chosen
* Improved Camera Updated WotC       
* Ink and paint
* Instant Avenger Menus - WOTC
* iSky Big LW2 Name Mod
* Less overwatch lockups
* LOS Preview Ability
* Make Heals Persist
* Missing FX Packages Fix + Resource
* Moddable DLC Weapons
* More Cities
* More Mission SitReps
* More Nations and Names WotC
* More Points Of Interest (WOTC)
* More Resistance Order pages
* Multiple Covert Actions - Needs new game
* Narrative Control
* No Drop-down Lists With Controller Support
* No Reveal Cinematics
* Numeric Health Display
* Overwatch All/others
* Peek From Concealment UI Fix (REQUIRES Gotcha Again to function)
* Recruit Multiple Heroes From All
* Reliable Ever Vigilant
* Remove Missing Mods for WotC
* Reward Decks Refresher
* Show Health Values
* Show More Buff Details
* SIGINT Soldier Nicknames
* Skirmisher Cape
* Smart Overwatch All (fomerly "Quick End Turn") [WotC] [XComAI.ini version that knows about SteadyWeapon and OneForAll](https://github.com/long-war-2/lwotc/wiki/SmartOverwatchAll-XComAI.ini)
* Smooth Scrolling
* Soldier's development
* Soundtrack Restoration
* Soundtrack Restoration WotC + TLE
* SPARK Ammo Slot [WOTC]
* Spart's DLCBashes                                                                                
* Spart's ResistanceBashes                                                                         
* Still Stop Wasting My Time
* Stop Wasting My Time - WotC
* SWR Full Crew Avenger WotC
* [WOTC+Classic] TacticalUI KillCounter - use RustyDios version is reccomended [WOTC] Tactical UI Kill Counter Redux
* Tower Detection Fix [WOTC]
* Turrets Are Cover [WOTC]
* Unrestricted Customization WOTC
* Unrestricted Skirmisher Reflexes
* Upcoming Events [WotC]
* Upcoming events in hours WOTC
* Warden Gear [WOTC Now Friednly]
* Wear Armour On Avenger
* WOTC - Configurable Headshots
* WOTC dropship naration blackscreen fix
* WotC Enhanced AoE Preview
* WOTC Flawless
* WOTC Katana Pack Reloaded
* WotC Mod Everything Reloaded
* WOTC New Heads Pack
* WOTC Save Games Delete All Option
* WOTC Show Health Values
* WotC Stealth Overhaul
* WotC Tactical Suppressors
* WotC: Color Coded Bonds
* Yet Another F1
* More Cities WotC
* [WOTC] Civilians Revamped
* WotC: Show GTS Class Counts 

## User Requests (a.k.a. Community Wish-list)
_Mods that are commonly requested. Feel free to subscribe to them and test them out. Report back with your findings._

* More Resistance Ops
* WOTC Electrical Damage Consistency
* Cross Weapon Training
* [WOTC] Disposable Rocket Launchers
* [WOTC] Soldier Development
* Mod Achievement System
* New Countries
* [WOTC] Spart's Standalone Multipurpose Combat Rifles_ - Note: visual changes only, damages are the same as default weapons of same type.
* No rank up throttling
* [WOTC] SPARK Repair Fix
* Facilities+
* Metal Over Flesh: Redux
* [WotC] Mission Overhaul: Core
* [WotC] Mission Overhaul: Mercury
* [WOTC] The Hive
* [WotC] World War L 

### Additional mods currently tested by p51douglas:

_(5/20/21)_  The mods I have in my list are here: [p51douglas' LWOTC Modlist](https://steamcommunity.com/workshop/filedetails/?id=2057088483). Please note that this list WILL make your game harder. Not recommended for inexperienced WOTC/LWOTC players and suggested difficulty is Veteran/Commander. Please contact me on Discord with issues or feedback.

### Four collections of currently in use, compatible but not in use, incompatible and in-need-of-more-testing, by Kaeso Venator:

_(4/12/20)_  The following link should take you to my collections: [Kaeso Venator's LWOTC mods collections](https://steamcommunity.com/profiles/76561198003846807/myworkshopfiles/?section=collections). I'll try to expand the descriptions as needed. The currently in use mods will make your game easier, and I am planning to remove several of them for the next campaign. If you have any questions, contact me on Steam or on Discord (Venator#8754)