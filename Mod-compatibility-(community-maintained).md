**This is a community-maintained list of mods and how they interact with Long War of the Chosen.**

### General Note:

**_Mods created for the original Long War 2 will not be compatible unless they are also compatible with WoTC. There is no point in listing all of them as incompatible so we'll focus on the the ones that work. If an LW2 mod is not listed as compatible it is safe to assume that it will not work._**

***Join the #modcompatibility conversation on the [LWotC Discord](https://discord.gg/7Q7YkB9 ) to get the latest updates.***

### Testing Tips:
* Only mods compatible with WotC can possibly be compatible. If it isn't compatible with WotC it will not work with LWotC. This doesn't mean that vanilla or LW2 specific mods are automatically incompatible, but you do need to test anything not specifically noted as compatible and many will not be.
* Install [Remove Missing Mods for WotC](https://steamcommunity.com/sharedfiles/filedetails/?id=1127050498) and use it if you need to remove a conflicting mod. There is no 100% guarantee that it will prevent save corruption, but it should allow you to continue testing.
* Nearly all cosmetic mods and voice packs will work out-of-the-box
* Read each mod’s descriptions and comment section thoroughly, there are quite a few abandoned mods and it is worth a few minutes to avoid hours of frustration when you are twenty hours into your campaign and you get an unsolvable CTD.
* War of the Chosen was released on August 29th, 2017 if a mod has not been updated since that date, and it is not specifically identified in the description or comments as “works with WotC” it is a safe bet that that mod will not be compatible.
* Remember that even mods compatible with LWotC can, and do, conflict with each other. So don't assume that just because you are having issues with a mod that LWotC is to blame.
* Check out the [Alternative Mod Launcher](https://www.reddit.com/r/xcom2mods/comments/7joq13/alternative_mod_launcher/) and stay updated by joining the [discord](https://discord.gg/tBcQ97j). It is a much better resource than the default launcher.
* The Alternative Mod Laucher sometimes shows "Conflict found for 'X2Action_MoveClimbWall'" and this ClimbWall override is a method that several mods (ABA, MOCX, WWL, ...) use to enable wall climbing animations for units that previously didn't have any. All those mods do exactly the same thing here, so it's not a conflict, it's just redundancy. You can safely ignore it. [From DerBK's Super FAQ](https://steamcommunity.com/sharedfiles/filedetails/?id=1126623381).


### Mods Required by LWotC: 
**_Install these prior to starting your first campaign_**

* Better Second Wave Mod Support
* Wotc: robojumper's Squad Select
* [WotC] Mod Config Menu
* [WOTC] Revert Overwatch Rules Change
* [WOTC] Dedicated Pistol Slot (Supports LW2 Secondary Weapons, Autopistols Overhaul and Primary Secondaries)
* [WOTC] Revival Protocol Fixes 

You can easily install these mods by subscribing to [this Steam Collection]( https://steamcommunity.com/sharedfiles/filedetails/?id=1921971985)

### Suggested Mods from the LWOTC Team ###

* [WOTC] Stats on New Promotion Screen
* [WOTC] Additional Icons 
* Evac All - WOTC 
* Gotcha Again
* TacticalUI Kill Counter
* Yet Another F1

You can easily install these mods by subscribing to [this Steam Collection](https://steamcommunity.com/sharedfiles/filedetails/?id=1878558598)

### Map Mod Compatibility:

**_Under no circumstances use a map pack that requires Missing Packages Fix - Parcels and Maps Edition or Doctor Mandarb's Map Pack for the time being, they will cause you to generate a mission that will cause a hard crash in the game 100% of the time as long as you are trying to run the game with those map packs enabled._**

**Compatible**

* None - _There are currently no map mods that have been shown to be 100% compatible. If you are successfully running map mods  please note that here (with your user name so we can follow up)._

**Not Compatible**
* Doctor Mandarbs Map-Pack (WotC)
* Missing Packages Fix - Parcels and Maps Edition
* Even More Maps! [WOTC]
* MGee's WOTC Highways


**Need Testing**

_There has been no definitive answer as to whether these mods work 100% of the time. Since they don't appear to require the Missing Packages Fix - Parcels and Maps mod they are the most likely candidates for compatibility_

* Eclipsezr Map Expansion
* Doctor Mandarbs Map-Pack (TLE)
* Map Expansion UPk
* [WOTC] Waterfowl's Map Pack
* MGee's Maps
* More Environmental Lighting Maps
* Darker Night Sky Tweak
* Even More PCPs!
* Dragon's Wilderness PCPs
* Maps by Vozati [WotC Edition]

### Mods possibly integrated into LWotC, or mods where the functionality is included, modified, or duplicated in LWotC. Eventually most fixes from LW2 should be ported to LWotC.

**_Don't install these mods, either vanilla or WotC versions_:**

* [WOTC] Perfect Information
* Better Laboratory
* BleedOutMod
* Detailed Soldier Lists
* Dragonpunk: Second Wave Plus
* EU Aim Rolls
* Explosions Destroy Corpses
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
* SWR Hidden Potential 
* SWR Not Created Equal
* Working Scientists
* [WOTC] New Promotion Screen By Default
* [WOTC] Tempest Combat
* [WOTC] Supreme Focus 
* [WOTC] Skillful Skirmishing 
* [WOTC] Not Enough Skirmishing 
* Templar Reflect on Parry 
* [WOTC] Hero Classes Rebalance 
* [WoTC] Long war Hero Perk pack 

### Mods that are undergoing some testing and/or require some manual changes to work with LWotC

_Stay updated on progress by checking the #modcompatibility and #lwotc-modding channels of the [LWotC Discord](https://discord.gg/7Q7YkB9)_

_There are three types of mods listed below:_

_1. Mods that are mostly compatible but might require some ini edits, or patches to function properly_

_2. Mods that work but have minor issues that would need to be fixed by the original mod author (or caretaker) but are playable in their current state._

_3. Mods that are not compatible yet or are actively being tested and tweaked by the community_

 * WOTC Cost-Based Ability Colours - mod functions, but causes some icons to be blank. Note: LW2 includes a similar functionality that conflicts with this mod. Open the Options > Abilities menu and check the "Use Base-Game Tactical Ability HUD" box, so that this mod's icons can work. Also note that this mod is often sited as the cause of the "Geoscape Lag" bug. So use at your own risk (Clibanarius edit: Changed XcomLW_Overhaul.ini's USE_ACTION_ICON_COLORS to FALSE and now black icons are gone and CBAC looks fine.)
* [WOTC] Unlimited Ability Icons - Ditto. The same info and warnings apply to this mod as well. It might be usable but you need to test it with your load order
 * Grimy's loot mod (WOTC) - item spawn rate not working as intended. Only will drop conventional-grade weapons by default right now. _Note: spawn rate can be adjusted in config file_
 * Quicker Start - Correctly skips Gatecrasher, but soldiers will not be awarded XP
 * Commander's Choice WOTC - Don't promote Rookies from the Mission screen, go to the armory instead.
 * Drone Reveal Animation - Activation effects remain suspended in the air after the drone goes through the animation
 * Don't unequip - It seems to work sometime, but soldiers still unequip in a few occasions.
 * [WotC] I am the commander here - Works fine, but there is some display issue in the promotion screen once AWC perks get respec. In particular, once respec, the old AWC perk location (XCOM row) is occupied by the pistol perk in same column, pistol row becomes empty, and new AWC perk goes to the empty row after pistol row. If respec again the same skill, they will swap location further.
* Yet Another F1 - _Note: It works but it is suggested hat you run Show More Buff Details with it_
 * WOTC Idle Suppression - technically mod functions as intended, but LW2 generally has a higher # of actors on screen at any one time, so the mod drains system resources very quickly.
 * Allies Unknown - As it adds a new faction on the map, but for some reason it causes the game performance in battle to go down considerably. _Note: This was the case in LW2 as well, it is unlikely to be corrected_
* Shadow Ops LW2 Class Pack - Requires a patch provided by Favid which is located in the Shadowops Discord channel https://discord.gg/MtzptKH. Also: "The juggernaut class won't be able to use the gauntlet out of the box, so check XComClassData.ini in the lwotc_shadowopsperkpack and under the juggernaut class there's a note saying that "gauntlet" may become "gauntlet_lw" in a future version - that version appears to be now so just change "gauntlet" to "lw_gauntlet" (seems to be how its referred to in lwotc files anyway) and all should be good."_@Nayrz_
* Chimera Perk Pack and Classes - _"(May work if you actively splice CPP abilities and/or disable CPP Long War scripts)"_ 
* Extended Information - Open the mod config menu settings for Extended Information and *disable* anything related to Aim Assist
* Musashi's RPG Overhaul - Undergoing testing, but it appears that you can make it compatible by removing the New Promotion Screen by Default (NPSBD) section of LWotC and so that RPGO can run. _A check for this may be included in a futur eupdate of LWotC which would eliminate the need to remove anything_. **This change has been implemented in Dev Test 10 - (updated  2020.03.05)**
* There is considerable work being done to make Raider Factions work with LWotC, curently they wil lfunciton in your game but require some edits for full playability. See the [#lowtc-modding](https://discord.gg/M9bryfU) channel in the LWotC Discord.

### LWotC Compatible Mods: 

_If a mod is on this list someone has tested it with LWotC and is confident enough to claim that they are compatible. Nothing in modding can ever be 100% accurate for every circumstance and load order, but installing these mods is probably a safe bet if you bear in mind that LWotC is still in Beta._

(updated 2019/12/30 - Deacon Ivory)

* (AL) APEX LEGENDS: Wraith [WOTC]                                                                 
* (AO) ASCENDANT ONE - Hebe's Outfit [WOTC]                                                        
* (B:R) BLACKLIGHT: RETRIBUTION -  Artemis's Gear [WOTC]                                           
* (B:R) BLACKLIGHT: RETRIBUTION -  Heavy Trooper's Gear [WOTC]                                     
* (B:R) BLACKLIGHT: RETRIBUTION -  Seal's Gear [WOTC]                                              
* (B:R) BLACKLIGHT: RETRIBUTION - Female Soldier Customization Pack [WOTC]                         
* (B:R) BLACKLIGHT: RETRIBUTION - Sniper's Gear [WOTC]                                             
* (BF4) BATTLEFIELD 4: Hannah's Gear [WOTC]                                                        
* (WOTC) Revival Protocol Fixes
* (WOTC) Zip Mode Combat Protocol Camera Fix
* (WOTC+TLP) Plasma Fan Fire Fix
* [WOTC] Additional Icons
* [WOTC] Additional Soldier Console Commands
* [WOTC] Advent Flashlights
* [WotC] ADVENT MEC for SPARK                                                                      
* [WotC] Armory Camera Tweak                                                                       
* [WOTC] Better Repeater                                                                                      
* [WotC] Bond To Header
* [WotC] Call of Duty: Black Ops III :: Helmets + Uniforms                                         
* [WotC] Call of Duty: Black Ops III :: Weapon Pack - Assets                                       
* [WotC] Call of Duty: Black Ops III :: Weapon Pack - Main Module                                  
* [WotC] Call of Duty: Infinite Warfare :: Weapon Pack - Assets                                    
* [WotC] Call of Duty: Infinite Warfare :: Weapon Pack - Main Module                               
* [WOTC] Cinematic Rapid Fire (and other abilities)
* [WOTC] Civilians Revamped
* [WotC] CoD: Black Ops III :: Shared Assets                                                       
* [WOTC] Dedicated Pistol Slot (Supports LW2 Secondary Weapons, Autopistols Overhaul and Primary Secondaries)
* [WotC] EU Psi Armor                                                                              
* [WotC] EW MEC Ports                                                                              
* [WOTC] Extended Perk Pack
* [WOTC] Extended Personnel Info
* [WOTC] Facility Clearing UI Indicator Fix                                                        
* [WOTC] Fair Lost Targeting
* [WOTC] Faster Reload Animations
* [WOTC] Free Reload Anytime                                                                       
* [WOTC] Gene Mods
* [WotC] Get A Rifle Grip! - Animation Fix                                                         
* [WOTC] Gotcha Again
* [WOTC] Hand to Hand Abilities
* [WOTC] Helmet Glass Fix Complete Edition                                                         
* [WOTC] Hours Insetad of Days
* [WOTC] Instant Loot
* [WotC] Insurgency: Sandstorm :: Weapon Pack - Assets                                             
* [WotC] Insurgency: Sandstorm :: Weapon Pack - Main Module                                        
* [WOTC] Invisible Parts For Hero Units                                                            
* [WOTC] Iridar's Akimbo Class
* [WOTC] Iridar's Weapon Skin Replacer
* [WOTC] Less Overwatch Lock Ups!                                                                  
* [WOTC] LifetimeStats
* [WOTC] Loot Mind Control
* [WOTC] LW2 Primary Secondaries
* [WOTC] Mechatronic Warfare: Total SPARK Overhaul
* [WotC] Melee Weapon Breakthrough
* [WotC] MGS4: Guns of the Patriots :: Haven Trooper Armor                                         
* [WotC] MGSV: TPP / MGO3 :: Scout Uniforms                                                        
* [WotC] MGSV: TPP :: Diamond Dogs Uniforms                                                        
* [WotC] MGSV: TPP :: DLC Sneaking Suits + Extras                                                  
* [WotC] MGSV: TPP :: Enforcer + Battle Armors                                                     
* [WOTC] Military Camouflage Patterns
* [WOTC] Mod Config Menu
* [WOTC] Modify Continent Bonus                                                                    
* [WOTC] New Target Icons                                                                          
* [WOTC] Numeric Health Display
* [WOTC] Passive Icons
* [WOTC] Peek From Concealment
* [WOTC] Peek From Concealment UI Fix
* [WOTC] Playable Titan Armor                                                                      
* [WOTC] Quick Soldier Info
* [WOTC] Random Soldier Info Mod                                                                   
* [WotC] Resident Evil: Hunk's Outfit                                                              
* [WotC] Resistance Firearms - Assets                                                              
* [WotC] Resistance Firearms - Attachments                                                         
* [WotC] Resistance Firearms - Main Module                                                         
* [WOTC] Revert Overwatch Rules Change
* [WOTC] Revival Protocol Fixes
* [WOTC] Robotic Spectre
* [WOTC] SECTION 9: CUSTOMIZATION PACK #1                                                          
* [WOTC] Shadow Ops Perk Pack
* [WOTC] Stats on New Promotion Screen                                                             
* [WOTC] System Infiltration 2.0
* [WOTC] Titanfall Sparks                                                                          
* [WOTC] TLP Conventional Weapons with Vanilla Attachments                                         
* [WOTC] TLP Magnetic Weapons with Laser Attachments                                               
* [WOTC] TLP Plasma Weapons with Visual Attachments                                                
* [WOTC] TLP Tier Replacer with Visual Upgrades                                                    
* [WOTC] Weapon Skin Replacer Configuration                                                        
* [WOTC] XCom Scamper
* [WotC][LWotC] Global Weapon Stat Changer
* [WOTC]EC Map Expansion (added 2019.09.27)
* [WotC+Classic] Reliable Smoke
* [WOTC+Classic] TacticalUI KillCounter
* [WOTC+TLP] Remove Rizzo
* Add Part Names
* Additional Mission Types Redux
* After max level advancement
* Allies Unknown Species Mod: Asari
* Allies Unknown Species Mod: Krogans
* Allies Unknown Species Mod: Quarians
* Allies Unknown Species Mod: Rogue ADVENT Hybrids
* Allies Unknown Species Mod: Salarians
* Allies Unknown Species Mod: Turians
* Allies Unknown Species Mod: Twi'leks
* Allies Unknown Species(?) Mod: HK-Series Droids
* Allies Unknown: War or the Chosen Edition
* Ammo Pocket Fix
* Annette Voice Pack (French Accent)
* Arms and Shoulders
* Arms and Shoulders: Asymmetric Arms
* Arms and Shoulders: Cross-Tier
* Ballistic shields
* Better Debug Camera (Unofficial WOTC Version)
* Better Second Wave Mod Support
* Black Market Usage
* Bondmates with More Benefits
* Buildable Geths
* Calmer Colors - Armor
* Calmer Colors - Eyes
* Calmer Colors - Hair
* Cannon Animation Redux
* Capnbubs Accessories Pack
* Clean Camera Angles Fix      
* Clean Cinematic
* COD Advanced Warfare Lennox/Ash Voice Pack - WTR
* CoD: MW2 :: Simon 'Ghost' Riley's Balaclava + Headgear
* CoD4: MWR - 'All Ghillied Up' Uniforms
* CoD4: MWR SAS Uniforms
* CoDG: The Ghosts' Balaclavas + Headgear
* Commander's Choice [WOTC & Vanilla]
* Cosmetic Katana Pack
* Cost Based Ability Colors - Requires editing LWotC's XComLW_Overhaul.ini. Set USE_ACTION_ICON_COLORS=FALSE
* Covert Action Missions
* Custom Bandanas - Armour Colours/Pattern
* Custom Face Paints
* Custom Soldiers Evac Zone Fix
* Custom Tattoos and Patterns
* DFHP_WOTC
* Disable any class
* Disable More VO
* DLC Breakthroughs Support
* Dor's Helmets
* Drimakus War Gear
* Drone Reveal Animation
* Eldritch Facepaints v1.2
* Empty Names (fixed)
* Empty Names [WOTC]
* Empty WOTC Deco Slots for XCOM Soldiers
* Evac All WotC
* Extract Corpses WOTC
* Faces of XCOM
* Flamer mod 2
* Free The Hood - WOTC
* Gravely Wounded Scars
* Grey Smoke Grenade
* Grim Style Armor
* Grimy's Loot Mod WOTC
* Hack Plus - WOTC
* Historical Camo Pack
* Hush Little Chosen
* Improved Camera Updated WotC       
* Ink and paint
* Instant Avenger Menus - WOTC
* iSky Big LW2 Name Mod
* Less overwatch lockups
* Long War Voices
* LOS Preview Ability
* Make Heals Persist
* Missing FX Packages Fix + Resource
* Moddable DLC Weapons
* More Breakthroughs
* More Cities
* More Mission SitReps
* More Nations and Names WotC
* More Points Of Interest (WOTC)
* More Resistance Order pages
* Multiple Covert Actions
* Narrative Control
* No Drop-down Lists
* No Reveal Cinematics
* Numeric Health Display
* One Million Colours
* One Million Colours Plugin For WOTC
* One Million SPARK Colours
* Overwatch All/others
* Peek From Concealment UI Fix (REQUIRES Gotcha Again to function)
* Perfect Information
* Playable XCOM 2 Aliens (added 2019.09.27)
* Primary Secondaries
* Recruit Multiple Heroes From All
* Reliable Ever Vigilant
* Remove Missing Mods for WotC
* Reward Decks Refresher
* Sabotage Covert Action Rebalance         
* SECTION 9: MOTOKO PACK [WOTC]        
* SECTION 9: SAITO PACK    
* Sensor Fences
* Show Health Values
* Show More Buff Details
* SIGINT Soldier Nicknames
* Skirmisher Cape
* Smart Overwatch All (fomerly "Quick End Turn") [WotC]
* Smooth Scrolling
* Soldier's development
* Soundtrack Restoration
* Soundtrack Restoration WotC + TLE
* SPARK Ammo Slot [WOTC]
* Spart's DLCBashes                                                                                
* Spart's ResistanceBashes                                                                         
* Still Stop Wasting My Time
* Stop Wasting My Time - WotC
* Stronger Templar Parry
* SWR Full Crew Avenger WotC
* [WOTC+Classic] TacticalUI KillCounter
* TITANFALL 2: Blisk's Gear [WOTC]                                                                 
* TITANFALL 2: BT-7274/Monarch Gear [WOTC]                                                         
* TITANFALL 2: Cooper/Lastimosa Gear [WOTC]                                                        
* TITANFALL 2: Grapple Pilot Gear [WOTC]                                                           
* TITANFALL 2: Holographic Decoy Pilot Gear [WOTC]                                                 
* TITANFALL 2: Northstar Gear [WOTC]                                                               
* TITANFALL 2: Ronin Gear [WOTC]                                                                   
* TITANFALL 2: Scorch Gear [WOTC]                                                                  
* TITANFALL 2: Viper Gear (WotC)
* Titanfall Gear
* Titanfall Male to Female Armor Swap
* Tower Detection Fix [WOTC]
* Turrets Are Cover [WOTC]
* Unrestricted Customization WOTC
* Unrestricted Skirmisher Reflexes
* Upcoming Events [WotC]
* Upcoming events in hours WOTC
* Warden Gear [WOTC Now Friednly]
* Wear Armour On Avenger
* WOTC - Configurable Headshots
* WOTC Advent Flashlights
* WotC Ballistic Shields
* WOTC Color Coded Bonds
* WOTC dropship naration blackscreen fix
* WotC Enhanced AoE Preview
* WOTC Extended Information
* WOTC Extended Personnel Info
* WOTC Facility Clearing UI Indicator Fix
* WOTC Fair Lost Targeting
* WOTC Female Hair Pack
* WOTC Flawless
* WOTC Katana Pack Reloaded
* WOTC Loot Mind Control
* WOTC Male Hair Pack
* WotC Mod Everything Reloaded
* WOTC New Heads Pack
* WOTC New Target Icons
* WOTC Nice Mission Debriefing
* WotC Revival Protocol Fixes
* WOTC Robotic Spectre
* WOTC Save Games Delete All Option
* WOTC Show Health Values
* WotC Stealth Overhaul
* WotC Tactical Suppressors
* WotC: Color Coded Bonds
* wotc: robojumper's Squad Select
* XCOM EU/EW Ports T1 Armor
* XCOM EU/EW Ports T2 Armor
* XCOM EU/EW Ports T3 Armor
* XCOM Old War Heros Voicepack
* XXL Tattoo Pack - War of the Chosen
* XXL Tattoo War of the Chosen
* Yet Another F1
* More Cities WotC
* WOTC Mechatronic Warfare: Spark Overhaul
* [WOTC] Civilians Revamped
* WotC Mod Everything Reloaded
* Show More Buff Details
* WotC: Show GTS Class Counts 

### User Requests (a.k.a. Community Wish-list)
_Mods that are commonly requested. Feel free to subscribe to them and test them out. Report back with your findings._

* More Resistance Ops
* WOTC Electrical Damage Consistency
* Cross Weapon Training
* [WOTC][WIP] Rocket Launchers by Iridar
* [WOTC] Disposable Rocket Launchers
* [WOTC] Soldier Development
* Mod Achievement System
* New Countries
* [WOTC] Spart's Standalone Multipurpose Combat Rifles_ - Note: visual changes only, damages are the same as default weapons of same type.
* No rank up throttling
* [WOTC] SPARK Repair Fix
* [WotC] Strip Weapon Upgrades and Customization
* A Better ADVENT: War of the Chosen
* A Better Chosen
* A Better Militia
* ABA: Better Missions PLUS
* Facilities+
* Metal Over Flesh: Redux
* Primary Secondaries
* [WOTC] Iridar's Akimbo Class
* [WotC] Mission Overhaul: Core
* [WotC] Mission Overhaul: Mercury
* [WOTC] The Hive
* [WotC] World War L 

### Additional mods currently tested by p51douglas (Paradex on Discord):

_Observant users will notice many mods from CreativeXenos and MrShadow listed but not all. I will likely not test everything they have produced. However, I feel its a safe bet if the ones listed here work fine, then the rest will too._

_(10/12/19)_ edit: moved mods confirmed working

_(10/13/19)_ edit: added several mods for testing

* A Better Arsenal for WOTC (Lite)
* A Better Start for WOTC (Lite)
* Additional Mission Types Redux
* Advent General Revamped
* Advent Priest Revamped
* Advent Psi Ops
* Aeronautic various outfit mods
* Armored Viper
* Berserker Omega
* Berserker Revamped
* Bio Division 2.0 (by extension all of the Bio* mods from MrShadow)
* Bio Events
* Chosen Dark Events Fix
* Creative Xenos Archons
* Creative Xenos Community Pose Pack
* Disable Edge Scrolling (highly recommended with 2+ screens!)
* Diverse Alien Pods WOTC
* EU Berserker
* Flame Viper WOTC
* Golden Path Missions Revamp
* Hero Pool v4
* Map Expansion UPk
* Missing Packages Fix & Resource
* Pathfinders
* Reliable Wounds
* Rend The Lost (*with loss of Headshot in the dev release, as of 10/12/19, this is not really useful anymore*)
* Resistance Weapon Upgrades WOTC
* Scientist Staff Slots WOTC
* Sectiod Abductor
* Simple True Concealment
* Skirmisher Rebalance
* SPARKS with AWC Abilities
* Spectre Revamped
* Subsonic Grenade
* Upgraded Rulers
* Weapon Upgrades Expanded WOTC
* WOTC Increase Combat Intelligence for Everyone

### LWOTC Testing and Suggested Mods - Deacon Ivory (Update 01/22/2020)

Mods that I'm currently running in a test campaign are located here: [Testing Collection on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=1928399590).  

Mods that I'm comfortable running and haven't noticed anything game-breaking (yet): [Suggested Mods for Beta 2.0 Collection on Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=1928380085). Bear in mind that I don't do balance testing only functionality testing. If it works consistently then I'll include it.

My current LWOTC Master list as a [Google Sheet](https://docs.google.com/spreadsheets/d/10XPHN7VK3tuBEQeGH0N5zxolUr-q1sZEtqvNj0gQuzI/edit?usp=sharing). 

_Definitely make a copy of this Google Sheet to use for yourselves. I don't leave these up for very long because Google Drive is not particularly secure and I get tired of the hundreds of spam messages asking for permission to edit it. I've begun migrating fully over to my Steam Collections, so start there when you are looking for my current mod lists._



