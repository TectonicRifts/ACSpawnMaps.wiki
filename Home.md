# Overview

This utility helps convert a pcap landblock to one that can be used in game. It is intended to help you re-create dungeons quickly and easily through a graphical interface, as long as there is a pcap of the dungeon's landblock.

It works best for standard dungeons (the kind you portal into) rather than hole-in-the-ground style dungeons. It also works well for landblocks that contain NPCs or other static objects (doors, acid floors, etc.).

# Requirements

Python 3.7 or later must be installed on the computer. To start the program, run the launcher. You must also download the landblock pcap files. The link is available on Discord.

# Guide

## Step 1 - Load the pcap landblock

A list of unique WCIDs found in the landblock will be shown.

The problem with pcap landblocks is that if a monster moved even a little, it could have been registered as a different monster. This can result in multiple copies of the same monster around the same spawn point, when there should have only been one.

You can reduce the occurrence of this issue by looking at only WCIDs that have been captured at the same location multiple times. This is where the slider at the top comes in. When set to 1 (the default), only WCIDs that have been seen at the same location more than once will be displayed. This allows for looking at only more reliable data. You could set this even higher but keep in mind some landblocks may have only been captured once. It might be necessary to reduce the slider to 0 to even see anything in those cases. The program will also calculate the distance between all identical WCIDs and automatically remove one of the pair that are too close together (by default, a distance of less than 2 units). This should remove most duplicates. 

Every time you change the slider, you must reload the landblock to see the results.

## Step 2 - Use the information from Step 1 to complete the form

A description of each field is provided below. When the required information is filled out, open the pcap landblock file again, but using the Step 2 option. A GDLE spawn map in json format will now appear in the same folder as the launcher of the program. This spawn map is ready to load in GDLE.

### Monster WCIDs (optional)

Enter or copy and paste the WCIDs of all monsters that you would like to link to a monster generator. The WCIDs must be separated by commas. **It is recommended to save this list in a text file somewhere in case you have to make adjustments and run the program again later.**

### Item WCIDs (optional)

Do the same for any items you see in the list that should be linked to an item generator.

### Ignore WCIDs (optional)

Enter any WCIDs that do not belong in this landblock, and you would like to exclude completely. This may include WCIDs for monsters or items that were captured from the landscape or that were dropped in the dungeon by players. 

### Monster Generator WCID

Enter the WCID of the monster generator you would like to use. By default, it is set to a 5-min monster generator.

### Monster Generator Location

This is required if any monster WCIDs have been entered. Paste the output of the /myloc command in game to set where the generator will appear. This must be in the format shown below.

0xC7B70462 [-49.356827 11.937032 162.404984] 0.999843 0.000000 0.000000 -0.017697

Usually, generators are placed near the entrance of the dungeon but can be placed at any location. They will still work as long as they’re in the same landblock.

### Item Generator WCID

Enter the WCID of the item generator to use. The default is a 25-sec item generator.

### Item Generator Location

This is required if any item WCIDs entered. Paste the output of the /myloc command to set where the item generator will appear.

### Landblock Description

Enter the name of the dungeon here.

### Nickname

This will appear in the edited by entry in the spawn map.

## Step 3 (optional) - Convert the GDLE spawn map to one that can be loaded in ACE

This option works in batch mode. Put all GDLE spawn maps to convert in a single folder then load the folder. All maps will be converted to SQL format and will appear in the same folder as the launcher of the program.

At this point, they are ready to load in ACE. Note that all existing entries and all existing links in the landblock will be deleted before the new entries and links are added. Thus, these files assume you are wiping the existing landblock rather than adding to it. 

# Common Issues

To see the results in game, you must have already made and loaded all of the monsters, items and other objects that you’re including in the landblock. Otherwise, the dungeon will still be empty.

The end result may not be perfect and manual adjustments to the spawn map might be needed to finish the dungeon.

The program does not support adding multiple generators with different respawn durations. At most it will add 1 monster and 1 item generator. For example, if a boss has to be on a different respawn timer, then a new monster generator with the appropriate timer will have to be added manually.