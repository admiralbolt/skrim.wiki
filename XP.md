# General
The total required xp for any level is: 10000 * GaussianSum(targetLevel - 1).  The xp required to get to next level is: 10000 * currentLevel.  If you're level 1 it takes 10000 xp to level up, if you're level 2 it takes 20000... Total xp is easier to look at as a chart:

Target Level|Total Xp
------------|--------
5|100,000
10|450,000
15|1,050,000
20|1,900,000
25|3,000,000
30|4,350,000
35|5,950,000
40|7,800,000
45|9,900,000
50|12,250,000
55|14,850,000
60|17,700,000
65|20,800,000
70|24,150,000
75|27,750,000
80|31,600,000
85|35,700,000
90|40,050,000
95|44,650,000
100|49,500,000

That's a lot of xp!  The xp to next level increase linearly while the xp received is constant.  Without any additional effort higher levels start requiring an enormous amount of time to achieve.  I don't want to force players to grind for xp though, so most skills have built in ways to increase the amount of xp you get as you level up (albeit minor).  Additionally xp bonuses help increase the amount of xp you receive as well:

* Each combat level grants a 1.5% xp boost.
* Each total skill level grants a 0.2% xp boost.

Botany, Digging, Mining, and Wooductting all involve gathering resources.  To avoid being able to break and replace the same item repeatedly, there are some checks in place to ensure that a block broken was not player placed.  However, blocks falling, explosions, and pistons interfere with the positions and can lead to incorrectly identifying player placed blocks.
The rest of this section will detail how much xp is given for each skill action, and why that choice was made.  The short list will be given up front in case you don't care about design philosophy.

## Blacksmithing

* Repairing -> 10 * repair amount
* Smelting:
  * Stone, Glass, Cracked Stone Brick -> 50
  * Nether Brick -> 60
  * Brick (from clay) -> 150
  * Hardened Clay -> 600
  * Iron Ingots -> 1200
  * Gold Ingots -> 3500
* Additional ingots DO provide xp.

Experience can be obtained in two ways, either repairing equipment or smelting ingots.  Repairing grants xp based on the total durability replenished to an item.  Since it costs levels to do so, it grants a significant xp boost.  First some numbers on durability in the following form {helmet, chestplate, leggings, boots, tool}

* Leather {56, 81, 76, 66, 0}
* Stone {0, 0, 0, 0, 132}
* Chainmail/Iron {166, 246, 226, 196, 251}
* Gold {78, 113, 106, 92, 33}
* Diamond {364, 529, 496, 430, 1562}

There are other items that can be repaired but this covers most of the important use cases.  Most of the time you won't be repairing diamond tools that have massive durability, but the xp reward should still be noticeable.  Repair xp is based on the amount that you repair, meaning using an item a single time then repairing it will give you less xp than repairing an almost broken item.

Smelting costs coal, time, and the actual item you want to smelt.  Stone & Glass are worth the least because they are the most common.  Cracked stone brick is worth slightly more than stone if you take the time to craft it.  Nether bricks are worth slightly more because they come from the nether even though they are common.  The rarer smelting blocks are incentivized to compete with smelting massive amounts of stone/glass.  Clay is ridiculously rare except in swamp biomes, which are ridiculously rare, therefore it's worth a shit ton.  As far as underground generation goes clay is rarer than gold is in fact, BUT it has a guaranteed vein per chunk in swamps which is a lot.  Iron is pretty common, but should be worth significantly more than the easily accessible smelting blocks.  Hardened clay is made from smelting clay blocks which are made up of 4 clay so they're worth 4 times as much, easy.  Iron & Gold are worth a fair amount since they're hard to come by. 

## Botany

* Poppy, Dandelion -> 100
* Houstonia (Azure Bluet), Oxeye Daisy, Tulips -> 200
* Blue Orchid, Allium -> 400
* Syringa (Lilac), Paeonia (Peony), Rose Bush -> 1000
* Sun Flower -> 2000
* Triggering fortune provides 200xp

The chart [Minecraft Wiki Flowers](http://minecraft.gamepedia.com/Flower) page contains a chart with the biome spawns and regeneration of flowers.  This chart was the primary determining factor in ranking flower xps.  The biggest jump happens between Allium & Syringa because Syringa, Paeonia, Rose bushes, and Sun Flowers don't regenerate unlike the rest of the flowers.  Additionally, these only spawn in specific biomes.  The classes are broken down as follows:

* Spawn & Regnerate in 5+ biomes: Poppy, Dandelion
* Spawn & Regnerate in 3 biomes: Houstonia, Oxeye Daisy, Tulips
* Spawn & Regenerate in 1 biome: Blue Orchid, Allium
* Spawn in 2 biomes: Syringa, Rose Bush, Paeonia
* Spawn in 1 biome: Sun Flowers

## Cooking

* Bread -> 50
* Cookie -> 10
* Baked Potato -> 100
* Beetroot Soup, Mushroom Stew -> 150
* Beef, Pork, Chicken, Mutton -> 250
* Fish -> 300
* Pumpkin Pie -> 350
* Salmon -> 400
* Rabbit -> 500
* Rabbit stew -> 600 (A grand total of 600 if you cooked the potato and rabbit too!)
* Cake -> Currently not implemented. :(

In general, foods that you have to cook are worth more than foods you can craft.  There is no extra barrier for items like bread and cookies.  However, items like pumpkin pie, rabbit stew, and cake require many items to craft.  Bread is easy and is worth the minimum xp.  Cookies come in batches of 8, so they are worth slightly more than bread.  Potatoes require cooking but are plentiful.  Beef, Pork, Chicken, and Mutton all come from common animals.  Although they can be bread, it still takes time and effort to get the meat and to cook it.  Fish/Salmon require a constant time to obtain and salmon is somewhat rarer than fish.  Eggs are probably the hardest ingredient to get in pumpkin pie, I suppose pumpkins are somewhat rare as well and only drop in quantities of 1.  Rabbits are slippery motherfuckers.  Rabbit stew requires 2 ingredients that need to be cooked as well as two additional veggies.

## Defense

* Mob/Player Damage -> 20 * damage dealt before armor.
* Shield Blocking -> 
  * Arrow (first time) -> 250
  * Arrow (subsequent) -> 25
  * Other damage (first time) -> 80 * damage prevented

From a design perspective, defense is a shitty skill, because there is no active way to actually get xp.  Until I figured how to check if your blocking with a shield.  :)  All is good.

## Demolition

* Blowing up TNT -> 5000
* Killing a creeper -> 100
* Crafting Dynamite -> 100
* Crafting BioBomb -> 250
* Crafting Napalm -> 500

Gunpowder is hard to come by.  Standardizing TNT xp also allows you to blow up whatever you like without worrying about optimizing your xp intake.

## Digging
* Dirt, Sand, Snow -> 50
* Grass -> 60
* Gravel -> 125
* Soul Sand -> 200
* Podzol -> 250
* Red Sand -> 375
* Mycellium -> 500
* Triggering fortune -> 200xp

I'm starting to get lazy with the explanations.

## Farming
* Wheat -> 100
* Beetroot -> 125
* Cocoa -> 150
* Carrot, Potato -> 250
* Pumpkins, Melon -> 400
* Hoe -> 10
* Triggering fortune -> 200xp

## Fishing
* Catching a Fish -> 1000xp
* Fortune -> 200xp

## Melee
* Dealing damage -> 30 * damage dealt
* Critically striking -> 200xp

## Mining
* Stone -> 50
* Netherrack -> 60
* Granite, Andesite, Diorite -> 80
* Coal -> 125
* Iron -> 250
* Quartz -> 300
* Red Stone -> 500
* Obsidian -> 600
* Gold -> 1000
* Lapis -> 1500
* Diamond -> 2000
* Emerald -> 3500
* Triggering Fortune -> 200xp

## Ranged
* Dealing damage -> 30 * damage dealt
* Headshots -> 50 xp
* Sneak attacks -> 50xp

## Woodcutting
* Oak -> 100
* Spruce -> 200
* Birch -> 250
* Jungle -> 300
* Acacia -> 300
* Dark Oak -> 300





