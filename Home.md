# StructureAPI

## What is StructureAPI?
StructureAPI is a plugin for Minecraft Servers (Bukkit/Spigot) that provides a convenient way for players to place building plans (e.g. schematics) in the MineCraft world. 

## Current features
* Generate plans from schematics
* Loading plans into a fancy menu
* Select plans from a menu
* Buy plans from a menu (requires Vault)
* Build a structure or continue construction of a existing one
* Demolish a structure
* Stop construction or demolition of a structure
* Structures don't overlap each other
* Substructures, structures may be placed inside other structures (configurable to enable/disable)
* Restore on server crash (Invalid structures are removed and their owners are refunded)

## Demo (Youtube)
https://www.youtube.com/watch?v=c7G0psVaBcQ

## Quick Start
1. Download schematics from any website (for example [[http://www.minecraft-schematics.com/|minecraft-schematics.com]])
1. Place the downloaded schematics within "plugins/SettlerCraft-StructureAPI/generate"
1. Start the server or execute the command "stt generate plans" in the server console
1. Place the schematics together with the generate XML in "plugins/SettlerCraft-StructureAPI/plans"
1. Restart or reload the server
1. Plans are now available in the menu, you can open the menu by either using the /stt menu or /stt shop

**Note:**
There is a small requirement for loading the schematics into SettlerCraft. All schematics need to be placed in neutral position which means the schematic needs to be aligned to the east (front pointing to west), unless you don't care about it's orientation. You can do this by simply using the command '/stt:rotate [structureid][degrees]' which will rotate a schematic permanently. 