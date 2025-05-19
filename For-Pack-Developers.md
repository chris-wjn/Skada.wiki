# Getting Started
Hi, glad you chose to try out Skada!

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

### Weapons

In Minecraft most tools are defined as "Tiered Items." This is something that you would only know if you've taken a look at Minecraft's code, so don't worry if you haven't heard of this before. Tiers are something that are defined in java, and are how Skada identifies the "material" of a tool.

Before we get to what we need to do with tiers, let's learn how to identify them in java code. If you know your way around java and Minecraft's code, you can just go to the sourcecode of whatever mod it is you want and find the Tier enum. The thing you want is just the string representation of the enum.

WIP

### Armour

WIP