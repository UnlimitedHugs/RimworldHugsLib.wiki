# HugsLib wiki
This wiki should help you get started with the library and highlight some common use cases for the available systems. Please let me know if you find any inconsistencies or would like additional reference material.  

## Wiki pages:  
[ModBase reference](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/ModBase-reference): `ModBase` is the base class for all mods that want to use the facilities of the library. This is a good place to start.  

[Adding mod settings](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Adding-mod-settings): Easily add custom settings to your mod for the player to modify.  

[World data storage](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/World-data-storage): A system to store mod data in a save file independently of individual maps.  

[Mod update news](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Mod-update-news): Notify the player about major changes to your mod.  

[Harmony Wiki](https://github.com/pardeike/Harmony/wiki) (external link): Modify or add hooks to any method in the game. The Harmony library comes included with HugsLib.

[Converting detours to patches](https://github.com): This will help update existing detours to Harmony patches. Also includes common use cases for patching.

### Outdated material:
[Detouring](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/Detouring) (A16): Replace methods in the base game with your own. This system has been replaced by the Harmony library- see (((this page))) on how to migrate your detours.

[GUI injection](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki/GUI-injection) (A16): Add callbacks to the drawing method of any window in the game. This system has been replaced by patching- see (((this page))) on how to convert existing injections to patches.  
