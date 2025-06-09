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

These json files _could_ technically be created manually, but as you can imagine, it would be incredibly tedious and time-consuming to create a json entry for every weapon, armour piece, and mob in your modpack. This is where Skada's auto-generation system comes in. Using commands, Skada will generate these files for you. You can create json files for each type: weapons, armour, or mobs, and choose which namespace you'd like to create a json file for. Use "all" to generate files for all namespaces currently loaded. For weapons and armour, Skada will populate the json file with any item that has attribute modifiers for the specified equipment slot (hand for weapons, head/chest/legs/feet for armour). For mobs, the json file will be populated with any living entities that are not projectiles.

`/skada generate (weapons/armour/mobs) (all/<modID>)`

Now, in the config folder of your pack, navigate to the skada folder to find all the new files that were just generated. Take a peek inside, and let's quickly go over what we're looking at.

### Weapons

```
"diamond_sword": {
    "attack_types": {
      "skada:slash": {
        "maxReach": 3.0,
        "attackSpeedMod": 1.0,
        "damageBonus": 0.0,
        "failChance": 0.2,
        "lethality": 0.7,
        "accuracy": 0.58,
        "minReach": 0.25
      },
      "skada:thrust": {
        "maxReach": 3.0,
        "attackSpeedMod": 0.75,
        "damageBonus": 0.0,
        "failChance": 0.1,
        "lethality": 5.5,
        "accuracy": 0.95,
        "minReach": 1.0
      }
    },
    "spread": {
      "powerBudget": 1.0,
      "ratios": {
        "skada:basic": 1.0
      }
    },
    "weight": 0.6
}
```

Here's what a typical weapon might look like, with this particular example being a diamond sword. There are three elements to a weapon's data: Attack Types, Elemental Spread, and Weight. Let's go over each of them.

**Attack Types**: Here is where you can define which attack types the weapon can use, and the stats for each of them. You'll notice here that the diamond sword can both slash and thrust. The only requirement here is that a weapon has at least one attack type, and a max of all three. Inside each attack type, there a few stats:

* **Max Reach**: Exactly what you might expect. The maximum distance a target can be from the player to be able to hit them. 3 is the default for vanilla minecraft.

* **Attack Speed Mod**: How much of the weapon's attack speed this attack uses, given as a percentage (0.0-1.0). A diamond sword's attack speed is 1.6, so the slash attack has 1.6 attack speed, and the thrust attack has 1.2.

* **Damage Bonus**: Bonus to attack damage for this attack type. For ranged weapons, this is a flat bonus to projectile velocity.

* **Failchance**: Chance on hit to critically fail.

* **Lethality**: A new stat that interacts with armour toughness. Behaves differently depending on attack type. Read User wiki for detailed explanations.

* **Accuracy**: Percentage accuracy that this attack has. Again, read user wiki for a detailed explanation of this stat.

* **Min Reach**: Minimum distance the target must be _away_ from the player to deal regular damage.

That's it for attack types, let's move on.

**Elemental Spread**:  Represents what percentage of the weappons's damage should be converted to what element. Power budget reflects how much percentage of the weapon's damage will be kept when converting to elemental damage— essentially just a damage modifier. In the ratios section, you can add however many elements as you want. Any leftover percentage will be kept as basic damage.

**Weight**: Only used in auto-generation as of now, more features planned for later. Touching this shouldn't actually do anything yet.

To denote a weapon as ranged, add a field called `ignore_attributes: true`. This will ensure Skada knows which weapons shouldn't have their attributes transferred to the player, and have their damage bonus converted to velocity bonus.

### Armour

```
"leather_chestplate": {
    "elemental_resists": {
      "skada:heat": 1.0,
      "skada:cold": 1.0
    },
    "attack_type_resists": {
      "skada:strike": 1.0
    },
    "armour_bonus": 0.0,
    "armour_toughness_bonus": 1.32
}
```

This is what an entry for armour might look like.

**Elemental Resists**: Must take the registry name of the elements, which as of now is always skada:(element name). Uses addition, so in this example, leather chestplates have +1 heat resist and +1 cold resist. Can be negative.

**Attack Type Resists**: Same as elemental resists, but for attack types. Can be negative.

**Armour Bonus**: Addition modifier for vanilla armour attribute. Can be negative.

**Armour Toughness**: Addition modifier for vanilla armour toughness. Can be negative. Reminder that Skada uses armour toughness a lot more than vanilla, so most if not all armour sets should include some level of armour toughness.

### Mobs

```
"magma_cube": {
    "parents": [
      "minecraft:slime"
    ],
    "attackType": "skada:strike",
    "extraModifiers": {
        "skada:element.heat_resist": [
            {
            "amount": 3.0,
            "operation": 0
            }
        ],
        "skada:element.cold_resist": [
            {
            "amount": -2.0,
            "operation": 0
            }
        ]
    }
}
```

Finally, here's what an entry might look like for a mob.

**Parents**: Enter any other mob registry name for this mob to inherit the extra modifiers from any number of other mobs.

**Attack Type**: What attack type this mob attacks with. Keep in mind, some mobs will end up not using this field, such as the blaze.

**Extra Modifiers**: Additional attribute modifiers to attach to this mob. I'd recommend reading the minecraft wiki on attribute modifiers before doing this part.

*Now, before you rush off to start making stats, hold on just a sec*. You might notice that all the entries you just generated are rather... blank. Default, maybe, but certainly not usable. _Do I really have to put numbers in for all of these?_

No.

Well, maybe if you're a psycho or something you would like to do that, but I don't have the patience. Luckily, there's a solution. Keep reading!

# Item Stat Auto-Generation

Skada features a way to auto-generate item stats, which should take care of a large portion of the work of balancing items for you. To generate an item's stats, Skada looks at the *material* of the item, and the *form* of the item. Material is what the item is primarily made of (diamond, iron, etc.) and the form is what the item actually _is_ (sword, axe, chestplate, etc.)

Unfortunately, I couldn't think of a clever way to autogenerate stats for mobs, so those have to be done manually.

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
So, what do these properties actually mean? Each of these properties influence certain stats on the generated weapon. I do not intend for the properties attributed to materials to be fiddled with the goal in mind of achieving _specific_ stats on weapons. If you want to do that, go manually edit the weapon itself. My goal with these material properties is to enter numbers that you feel make sense for this material, and let the algorithm work its magic.

For those of you who want to know _exactly_ how these things affect weapon stats, there'll be a seperate wiki page for it. Bloody nerds. 

**Weight**: This is the weight of the material in kilograms per cubic inch. I know it's kinda weird to mix metric and imperial, but I wanted to work with the real life material weights, and this is the best unit I could find to give values within a workable range. If you're creating values for a fictional material, make sure to look at the scale of the number that should go here by looking at my json files for the vanilla materials (diamond = 0.06, iron = 0.13, etc).

This is the website I used to get the weight for real life minerals https://www.aqua-calc.com/calculate/volume-to-weight. Obviously, feel free not to use real life values and do whatever you want.

**Hardness**: The hardness of the material, which essentially means how hard it is to scratch, dent, or otherwise deform the material in any way. I based this on Mohs Scale, which is a scale from 1-10 rating minerals' hardness. Note that when materials are very hard, they also tend to be very brittle— in real life at least.

**Toughness**: The opposite of hardness, representing the material's ability to absorb energy before fracturing or breaking. It reflects how well a material can withstand impact, shock, or sudden forces without cracking. Toughness combines two properties: strength (resistance to deformation) and ductility (ability to deform without breaking). As you might expect, when materials are very tough, they tend not to be very hard. Think of plastic, for example.

**Flexibility**: The ability of a material to bend or deform without breaking and then return to its original shape. In other words, it measures how much a material can flex, twist, or bend before it experiences permanent deformation or snaps.

**Elemental Spread**: An entirely made up property, obviously. This spread is directly to applied to weapons that are made of this material.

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
If you want to add more entries, just separate them with commas. The last entry should NOT have a trailing comma, or the file will not be loaded.

Now, let's go over what each of these properties mean.

**Size**: The amount of material in the business part of the weapon (i.e, not including the handle). This is more or less an arbitrary number that I was basing off of cubic inches. You can find what I put in the default files, but feel free to put whatever you think is accurate.

**Attack Types**: This is where you can define what attack types weapons with this form will have. This combines with the material data above to decide which attack types a generated weapon with this form will have, and what the stats of that attack type is.

**Effective Weight**: The percentage of the weapon's weight that is behind the attack when using that attack. Imagine a sword. When stabbing, the entire weight of the weapon is behind the impact point. When slashing, only part of the blade's weight is behind the impact point.

**Min Reach**: Directly put into the min reach field of this attack type on the resultant weapon.

**Max Reach**: Directly put into the min reach field of this attack type on the resultant weapon.

**Attack Speed Modifier**: Directly put into the min reach field of this attack type on the resultant weapon.

### Conclusion

By now, I'm hoping you're starting to see why this system is useful. If a mod adds a wooden halberd, stone halberd, iron halberd, etc, all of those items will have appropriate stats automatically generated by Skada when you run the command to generate weapons. Of course, you can go and edit them manually also if they aren't precisely to your liking.

Now that you have a couple json files ready for use, let's put them in the datapack! As a reminder, in the datapack folder, your tier json files should be inside the folder called "tier", and by_item.name.json should be in the folder named "weapon", which is where the tier folder is located.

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

**Elemental Resists**: These values will be applied to armour pieces of this material. Takes the registry name of elements, which should always just be skada:____ until someone, or me, makes an addon that adds more.

**Attack Type Resists**: Works the same way as elemental resists, but for attack types.

**Armour Bonus**: A bonus to armour, applied to any armour piece of this material.

**Armour Toughness Bonus**: Same as with armour bonus, but for armour toughness. Remember, Skada integrates armour toughness way more than vanilla, so you want nearly every armour set to have at least some toughness (which is why leather gets a bonus in this example).

### Form

Form data for armour works the exact same way that weapon form data works, just with slightly different properties. Create the following file structure:

data/(datapackname)/generator_data/armour/by_item_name.json

Open by_item_name.json. We're gonna do the exact same here.
```
{
  "helmet": {
    "element_resist_ratio": 1.0,
    "attack_resist_ratio": 1.0,
    "armour_ratio": 0.21,
    "armour_toughness_ratio": 0.21
  },
  "chestplate": {
    "element_resist_ratio": 1.0,
    "attack_resist_ratio": 1.0,
    "armour_ratio": 0.33,
    "armour_toughness_ratio": 0.33
  },
  "leggings": {
    "element_resist_ratio": 1.0,
    "attack_resist_ratio": 1.0,
    "armour_ratio": 0.29,
    "armour_toughness_ratio": 0.29
  },
  "boots": {
    "element_resist_ratio": 1.0,
    "attack_resist_ratio": 1.0,
    "armour_ratio": 0.17,
    "armour_toughness_ratio": 0.17
  }
}
```
This is what the default one looks like. Note that there are only four entries, and I'd expect there not to have to be many more, unless some mod names all their chestplates, "hauberk" or something.

All the values here are ratios that change what the expected values would be from the material. So, following the example from leather, a leather chestplate would get:

+1 Heat Resist
<br>+1 Cold Resist
<br>+1 Strike Resist
<br>+(0.33)(4)=1.32 Armour Toughness

Note that the default values I have for armour and armour toughness ratio add to 1.0, essentially meaning that whatever is entered for the material armour and armour toughness bonuses will be distributed among the armour pieces based on how much material is used to craft them. This may be something you want to change based on preference.

### Conclusion

Your datapack should now look something like this!
![7d7a1930322be3d9afa973582ffdf9f2](https://github.com/user-attachments/assets/eee36ba8-de6b-4e4e-a345-8b62d9807e5f)

Maybe missing one or two files depending on what you didn't need. No need to include empty files or folders if you don't actually need all the generator features.

Go ahead and load up your game and the run the generation commands again.

# Finalizing your datapack

Once you've finished your auto-generation files, go find them in the config folder of your pack instance. We're going to put them into our new datapack.

Put the weapon info jsons (which should be in the format of (namespace).json) into data/(datapackname)/weapon_info

Put the armour info jsons (same name scheme) into data/(datapackname)/armour_info

Put the mob info jsons (yep) into data/(datapackname)/mob_info

And now your pack should be ready to go! Make any final touches to stats you want, for example if the auto-generation algorithm didn't get something quite how you wanted it. Drop this pack into your world folder and you're done.