# HugsLib wiki
This wiki should help you get started with the library and highlight some common use cases for the available systems. Please let me know if you find any inconsistencies or would like additional reference material.  

## Wiki pages:  
**[ModBase Reference](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/ModBase-reference)**: `ModBase` is the base class for all mods that want to use the facilities of the library. This is a good place to start.  

**[Adding Mod Settings](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Adding-mod-settings)**: Easily add custom settings to your mod for the player to modify.  

**[Mod Update News](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Mod-update-news)**: Notify the player about major changes to your mod.

**[Introduction to Patching](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Introduction-to-Patching)**: Hook into and modify and method in the game.

**[Custom Tick Scheduling](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Custom-Tick-Scheduling)**: Schedule efficient logic updates for your `Thing`s.

**[Quickstarter](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Quickstarter)**: Automatically load or generate a map when the game starts.

**[Requiring a Minimum HugsLib Version](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Requiring-a-Minimum-HugsLib-Version)**: Safely use new library features.

**[Mod Spotter](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Mod-Spotter)**: Identify first-time players of your mod.

## Update Notes
[HugsLib 7.2 Update Notes](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/HugsLib-7.2-Update-Notes)

[HugsLib 7.0 for Rimworld 1.1 update guide](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/HugsLib-7.0-for-Rimworld-1.1-update-guide)

[HugsLib 9.0 for Rimworld 1.3 API Changes](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/HugsLib-9.0-for-Rimworld-1.3-API-Changes)

### Outdated material
[World Data Storage](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/World-data-storage) (pre-1.0): A system to store mod data in a save file independently of individual maps.  

[Detouring](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Detouring) (A16): Replace methods in the base game with your own. This system has been replaced by the Harmony library- see "Introduction to Patching" above on how to migrate your detours.

[GUI Injection](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/GUI-injection) (A16): Add callbacks to the drawing method of any window in the game. This system has been replaced by patching- see the "Introduction to Patching" page above on how to convert existing injections to patches.  
