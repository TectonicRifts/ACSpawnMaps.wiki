# Overview

This utility helps convert a pcap landblock to one that can be used in game. It is intended to help you re-create dungeons quickly and easily through a graphical interface, as long as there is a pcap of the dungeon's landblock.

It works best for standard dungeons (the kind you portal into) rather than hole-in-the-ground style dungeons. It also works well for landblocks that contain NPCs or other static objects (doors, acid floors, etc.).

# Requirements

Python 3.7 or later must be installed on the computer. To start the program, run the launcher. The landblock files this program works with are found  [here](https://github.com/ACEmulator/ACE-PCAP-Dynamics-Exports)

# Guide

## 1. Load a landblock file

A list of unique WCIDs found in the landblock will be shown.

The problem with pcap landblocks is that if a monster moved even a little, it could have been registered as a different monster. This can result in multiple copies of the same monster around the same spawn point, when there should have only been one. The program deals with this by removing monsters with the same WCID that are too close together.

### Optional: 

Filter the landblock by origin x, y or z (or any combination of these). You can use this to only keep weenies that are within a certain coordinate range. Apply the filter before selecting monsters or items below. Every time you apply the filter you'll lose any selections you made.  

## 2. Select any monsters and items on the list

You can hold shift to select a range of entries at once or hold control to select multiple entries. The program will link any selected weenies to the first monster or item generator found in the landblock.

## 3. Select any weenies to ignore

These will be removed from the landblock. This is useful for any monsters or items that don't belong. For example, they may have been captured from the landscape or dropped in the dungeon by players. 

## Common Issues

* To see the results in game, you must have already made and loaded all of the monsters, items and other objects that you’re including in the landblock. Otherwise, the dungeon will still be empty.

* The end result may not be perfect and manual adjustments might be needed to finish the dungeon.

* The program does not support adding multiple generators with different respawn durations. At most it will use one monster and one item generator that were already in the landblock. For example, if a boss has to be on a different respawn timer, then a new monster generator with the appropriate timer has to be added manually.