# Getting Started
Hi, glad you chose to try out Skada!

To get started, you're going to need a datapack to fully make use of Skada's features. To do so, just make a folder named whatever you'd like. This will be the name of your datapack. Inside this folder, create a file called "pack.mcmeta". Ensure that the file extension is ".mcmeta". Open pack.mcmeta using notepad, or any other text editor of your choice, and enter the following text: 
```
{ "pack": { "pack_format": 15, "description": "(your description here)" } }
```
You should now technically have a functioning datapack, fit to be put in the datapacks folder in any world folder for 1.20.1. However, this datapack doesn't actually do anything yet, so let's add some content.

# Overview
Before we start, let's quickly go over how the backend of Skada works.

Weapon items, armour items, and mobs are given stats via json files located in resources. There are three directories that correspond to weapons, armour, and mobs respectively, and within these directories are where the json files are stored. Each json file is named after the namespace, or ModID of a mod, and each entry of this json file corresponds to an item or mob in that namespace. To view an example, look at the source code of Skada, where there are default json files for vanilla minecraft.

These json files _could_ technically be created manually, but as you can imagine, it would be incredibly tedious and time-consuming to create a json entries for every weapon, armour piece, and mob in your modpack. This is where Skada's auto-generation system comes in. Using commands, Skada will generate these files for you.

`/skada generate (weapons/armour/mobs) (all/<modID>)`

WIP