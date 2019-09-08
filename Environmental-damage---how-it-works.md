This page explains how environmental damage **should** work in the game.

## Destructible objects.
First, there is 3 types of destructible objects. All objects in UE3 is actors, so i will use this term.

Simple destructible actor like a table. It has only one parameter - toughness. If this object take damage >= toughness - it destroyed comlpeteley. All is simple.

Fractional destructible actor - usually floor or wall. It's basicaly the same as simple destructible actor, but can be destroyed by parts.

Annihilated actors. They have two stages of destruction - damaged and annihilated. And two toughness parameters. Usually - cars. When they damaged - they're put on fire and take some amount of damage each turn. When they annihilated - car explodes.

## How environmental damage **should** work:
First - destructible actor cannot be destroyed or damaged by multiple hits. Hot enough damage means no damage. There is one exception for now - targetable objects like gas barrels. They can be destroyed by multiple hits.

Every weapon have environmental damage parameter. Each hit cause calculation. If there is enough damage to change actor state - actor will be damaged/destroyed. If not enough - nothings happens except cosmetic animations/texture changes.

AOE damage weapon have falloff damage reduction mechanics. It works with environmental damage too. For now this mecanics is applyed to the grenades, rockets and shredgun/shredstorm.

How it works in the numbers:
Grenadier throw grenade into the car.
Car has damaged toughness 5 and annihilated toughness 10.
Grenade has 9 evironmental damage.
1. Game chacks perks of the grenadier. Sapper and combat engineer have bonus environmental damage. Sapper add 4, combat engineer add 8. Those numbers adds to the grenade environmental damage.
2. Random grase. There is a random +-20%. It calculates at second stage.
3. Falloff check. Environmental damage falls down at distance from the center of the explosion. Combat engineer perk negate this. For multishot abilities like mec rockets game will take nearest rocket for falloff damage modificator.

Now we can calculate environmental damage: damage=(base_damage + perks)\*random_modificator\*range_modificator

If damage < 5 - grenade do nothing.

If 5 <= damage < 10 - car will be damaged. It will be put on fire. Fire do 5 damage per turn, so car will explode at next turn.

If damage >= 10 - car explodes.

## Actor toughness
There is 4 values of the toughness in the game except indesructible.
1. Decorative. Just destroyed by any damage.
2. Standart = 5. Better think than it's weak. Wooden dining tables, wooden fences, trashbags, some walls betwen rooms and such things.
3. Strong = 10. Better think than it's standart. Most cover oblects in the game. Walls, plant pots, solid chairs and even trash barrells.
4. Reinforced = 15?. Some walls in the ADVENT buildings, walls of the prison cells, etc.