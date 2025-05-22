# Getting Started
Hi, glad you chose to try out Skada!

Before reading this, I highly recommend reading through the "Users" part of the wiki first to get an understanding of how Skada's systems work!

To get started, you're going to need a datapack to fully make use of Skada's features. To do so, just make a folder named whatever you'd like. This will be the name of your datapack. Inside this folder, create a file called "pack.mcmeta". Ensure that the file extension is ".mcmeta". Open pack.mcmeta using notepad, or any other text editor of your choice, and enter the following text: 
```
{ "pack": { "pack_format": 15, "description": "(your description here)" } }
```
You should now technically have a functioning datapack, fit to be put in the datapacks folder in any world folder for 1.20.1. However, this datapack doesn't actually do anything yet, so let's add some content.

# Overview
Before we start, let's quickly go over how the backend of Skada works.

Weapon items, armour items, and mobs are given stats via json files located in resources. There are three directories that correspond to weapons, armour, and mobs respectively, and within these directories are where the json files are stored. Each json file is named after the namespace, or ModID of a mod, and each entry in that specific json file corresponds to an item or mob in that namespace. To view an example, look at the source code of Skada, where there are default json files for vanilla minecraft.

These json files _could_ technically be created manually, but as you can imagine, it would be incredibly tedious and time-consuming to create a json entries for every weapon, armour piece, and mob in your modpack. This is where Skada's auto-generation system comes in. Using commands, Skada will generate these files for you. You can create json files for each type: weapons, armour, or mobs, and choose which namespace you'd like to create a json file for. Use "all" to generate files for all namespaces currently loaded. For weapons and armour, Skada will populate the json file with any item that has attribute modifiers for the specified equipment slot (hand for weapons, head/chest/legs/feet for armour). For mobs, the json file will be populated with any living entities that are not projectiles.

`/skada generate (weapons/armour/mobs) (all/<modID>)`

# Item Stat Auto-Generation

But generating the files with all the items listed is just scratching the surface! Skada also features a way to auto-generate item stats, which should take care of a large portion of the work of balancing items for you. To generate an item's stats, Skada looks at the *material* of the item, and the *form* of the item. Material is what the item is primarily made of (diamond, iron, etc.) and the form is what the item actually _is_ (sword, axe, chestplate, etc.)

So how do we use materials and forms to auto-generate item stats? What we'll do is write json files that define properties for these materials and forms, which the algorithm will then combine to make a unique statline for that item.

The properties we assign to the materials and forms of weapons and armour are a bit different, so lets tackle them individually.

## Weapons

### Material

In Minecraft most tools are defined as "Tiered Items." This is something that you would only know if you've taken a look at Minecraft's code, so don't worry if you haven't heard of this before. Tiers are something that are defined in java, and are how Skada identifies the "material" of a tool.

Before we get to what we need to do with tiers, let's learn how to identify them. If you know your way around java and Minecraft's code, you can just go to the sourcecode of whatever mod it is you want and find the Tier enum. The thing you want is just the string representation of the enum.

If you're not a programmer, don't worry. Load up your game and get into a singleplayer world. Hold whatever item it is you want to find the tier of, and use the command `/skada get materialName`. This will tell you the exact name of what you're looking for. Make sure to note this down, because we'll need this name later.

Now, let's actually make a json file. In your datapack, where your mcmeta file is, create the following folder structure:

data/(datapackname)/generator_data/weapon/tier

In this tier folder is where we'll put our tier property json files. Create a new file in this folder with the following naming convention:

(namespace).(tiername).json

To give an example, the ice dragon steel tier from Ice and Fire would need a json file named, iceandfire.‎dragonsteel_tier_ice.json

The format of the file should look like this (this is minecraft.netherite.json):

```
{
  "weight": 0.07,
  "hardness": 8,
  "toughness": 7,
  "flexibility": 3,
  "spread": {
    "powerBudget": 1.0,
    "ratios": {
      "skada:heat": 0.5
    }
  }
}
```
So, what do these properties actually mean?

**WEIGHT**: This is the weight of the material in kilograms per cubic inch. I know it's kinda weird to mix metric and imperial, but I wanted to work with the real life material weights, and this is the best unit I could find to give values within a workable range. If you're creating values for a fictional material, make sure to look at the scale of the number that should go here by looking at my json files for the vanilla materials (diamond = 0.06, iron = 0.13, etc).

This is the website I used to get the weight for real life minerals https://www.aqua-calc.com/calculate/volume-to-weight. Obviously, feel free not to use real life values and do whatever you want.

**HARDNESS**: The hardness of the material, which essentially means how hard it is to scratch, dent, or otherwise deform the material in any way. I based this on Mohs Scale, which is a scale from 1-10 rating minerals' hardness. Note that when materials are very hard, they also tend to be very brittle— in real life at least.

**TOUGHNESS**: The opposite of hardness, representing the material's ability to absorb energy before fracturing or breaking. It reflects how well a material can withstand impact, shock, or sudden forces without cracking. Toughness combines two properties: strength (resistance to deformation) and ductility (ability to deform without breaking). As you might expect, when materials are very tough, they tend not to be very hard. Think of plastic, for example.

**FLEXIBILITY**: The ability of a material to bend or deform without breaking and then return to its original shape. In other words, it measures how much a material can flex, twist, or bend before it experiences permanent deformation or snaps.

**ELEMENTAL SPREAD**: An entirely made up property, obviously. Represents what percentage of the resultant item's damage should be converted to what element. Power budget reflects how much percentage of the weapon's damage will be kept when converting to elemental damage— essentially just a damage modifier. In the ratios section, you can add however many elements as you want. Any extra percentage will be kept as basic damage. So, in this example, the spread field makes netherite weapons deal 50% heat 50% basic damage. But, if you changed the power budget to, say, 2.0, netherite weapons would deal 100% heat 100% basic damage.

Now, what should you put for these? That's entirely up to you. I based the hardness, toughness and flexibility on a scale of 1-10, but you could very well go over 10 if you wanted to make something a lil crazy. On the other hand, **never** put values less than or equal to 0 for weight, hardness, toughness, or flexibility. The game will crash.

### Form

Form entries are done by matching item names. For example, we'll have an entry for "sword", and then any item with "sword" in its registry name will take the form data for "sword". The matching is word-strict, meaning "Diamond Pickaxe" will not find a match with "Axe", even though the word axe appears in pick**axe**.

Unlike tiers, all your specified form properties are going to be put in one file. So, first, let's go and make that file. Create the following structure.

data/(datapackname)/generator_data/weapon/by_item_name.json

Now, open by_item_name.json. We'll start by just adding one entry for a "halberd":
```
{
  "halberd": {
    "size": 9,
    "attackTypes": {
      "skada:slash": {
        "effectiveWeight": 0.7,
        "minReach": 2.0,
        "maxReach": 4.5,
        "attackSpeedMod": 1.0
      },
      "skada:thrust": {
        "effectiveWeight": 0.5,
        "minReach": 3.0,
        "maxReach": 5.0,
        "attackSpeedMod": 0.9
      }
    }
  }
}
```
Now, let's go over what each of these properties mean.

**Size**: The amount of material in the business part of the weapon (i.e, not including the handle). This is more or less an arbitrary number that I was basing off of cubic inches. You can find what I put in the default files, but feel free to put whatever you think is accurate.

**Attack Types**: This is where you can define what attack types weapons with this form will have. There's no restrictions on how many attack types a weapon must have, so feel free to give every weapon all 3 attack types, or just 1, or whatever you want for your pack. Personally, I imagine a halberd as being able to slash with the axe part, and poke with the spear part, so I decided to give it a slash attack and a thrust attack. But, if I wanted halberds to only be able to slash, I could do the following:
```
{
  "halberd": {
    "size": 9,
    "attackTypes": {
      "skada:slash": {
        "effectiveWeight": 0.7,
        "minReach": 2.0,
        "maxReach": 4.5,
        "attackSpeedMod": 1.0
      }
    }
  }
}
```
Or if I wanted halberds to have all three attack types, I could do this:
```
{
  "halberd": {
    "size": 9,
    "attackTypes": {
      "skada:slash": {
        "effectiveWeight": 0.7,
        "minReach": 2.0,
        "maxReach": 4.5,
        "attackSpeedMod": 1.0
      },
      "skada:thrust": {
        "effectiveWeight": 0.5,
        "minReach": 3.0,
        "maxReach": 5.0,
        "attackSpeedMod": 0.9
      },
      "skada:strike": {
        "effectiveWeight": 0.1,
        "minReach": 1.0,
        "maxReach": 3.0,
        "attackSpeedMod": 1.0
      }
    }
  }
}
```
Obviously, giving weapons more attack types will make them stronger and more versatile, so think about the balancing of your pack when designing these.

**EFFECTIVE WEIGHT**: The percentage of the weapon's weight that is behind the attack when using that attack. Imagine a sword. When stabbing, the entire weight of the weapon is behind the impact point. When slashing, only part of the blade's weight is behind the impact point.

**MIN REACH**: Minimum distance in blocks the target must be away from the player when using this attack to deal full damage

**MAX REACH**: Maximum distance in blocks the target can be away from the player for this attack to hit

**ATTACK SPEED MODIFIER**: The percentage of the weapon's attack speed that will be used for this attack

By now, I'm hoping you're starting to see why this system is useful. If a mod adds a wooden halberd, stone halberd, iron halberd, etc, all of those items will have appropriate stats automatically generated by Skada when you run the command to generate weapons. Of course, you can go and edit them manually also if they aren't precisely to your liking.

Sometimes, a weapon won't be a tiered item though, and in this case, Skada won't be able to auto-generate stats. The item will still go in the json file though, just with defaulted stats instead of custom ones. These items, which are usually things like bows, or unique items from mods, you will have to do manually.

## Armour

Armour works pretty similarly to weapons, so I'll be more brief in this section. We still have the same concept of "form" and "material," but the json files are gonna look a bit different.

### Material

_Sorry to all my American friends out there, Skada uses the british english spelling of armour!_

Whereas weapons use tiers, armour uses "Armour Material". It works the exact same way as tiers, though, so you can go ahead and boot up your game to use the same command as earlier to find the right names for your files.

Create the following file structure:

data/(datapackname)/generator_data/armour/material

And just like before, our filenames are gonna look like this:

(namespace).(armourmaterialname).json

And, to give another example, the Zanite armour material from The Aether Mod would look like this aether.zanite.json

The format of these files should look like so (this example is minecraft.leather.json):

```
{
  "element_resists": {
    "skada:heat": 1.0,
    "skada:cold": 1.0
  },
  "attack_type_resists": {
    "skada:strike": 1.0
  },
  "armour_bonus": 0.0,
  "armour_toughness_bonus": 4.0
}
```

**ELEMENT_RESISTS**: These exact values will be applied to all the armour pieces. From the example, leather helmet, chestplate, leggings, and boots will all get +1 heat resist and +1 cold resist.

**ATTACK_TYPE_RESIST**: Works the same way as elemental resists, but for attack types.

**ARMOUR_BONUS**: Acts as a bonus to armour, multiplied differently for each armour piece

WIP