## The ModBase class
The easiest way to access the facilities and events HugsLib provides is to create a class that extends `HugsLib.ModBase`.  
To access the type in Visual Studio the HugsLib dll must be added as a reference to your project. It's also recommended to add add the [checker assembly](https://github.com/UnlimitedHugs/RimworldHugsLibChecker) to your mod to make sure the library is installed when the mod is loaded.
  
When a type extends ModBase, it will be automatically instantiated by HugsLib on game start. Make sure that your class has a parameterless constructor, which can be private if you prefer.

## Properties

### ModIdentifier
Each ModBase class needs to have a unique identifier. Provide yours by overriding the `ModIdentifier` property. The identifier will be used in the settings XML to store your settings, so avoid spaces and special characters. You will get an exception if you provide an improper identifier.

### Logger
The Logger property allows a mod to write identifiable messages to the console. Error and Warning methods are also available. Calling:  
`Logger.Message("test");`  
will result in the following console output:  
`[ModIdentifier] test`  
Additionally, the Trace method of the logger will write a console message only if Rimworld is in Dev mode.

### ModIsActive
Returns true if the mod is enabled in the Mods dialog. Disabled mods would not be loaded or instantiated, but if a mod was enabled, and then disabled in the Mods dialog this property will return false.

### Settings
Returns the `ModSettingsPack` for your mod, from where you can get your `SettingsHandle`s. See the wiki page of creating configurable settings for more information.

## Events
To receive events from the HugsLib controller the extending class must override the methods provided by `ModBase`. The following are the events that can be received:

### Initialize
Called once when the mod is first initialized, closely after it is instantiated.  
If the mods configuration changes, or Defs are reloaded, this method is **not** called again.

### DefsLoaded
Called after all Defs are loaded.  
This happens when the game is started, as well as when Defs are reloaded and the mod configuration changes. This is a good time to inject any procedural defs. Make sure you call `HugsLib.InjectedDefHasher.GiveShortHasToDef` on any defs you manually instantiate to avoid def collisions (it's a vanilla thing).  
DefsLoaded is also the recommended place to get your settings handles. The reason being, that when the player changes the game language, `DefsLoaded` will be called, and the settings handles will be updated with strings in the proper language.  
Keep in mind, that `DefsLoaded` will be called even after your mod is disabled in the Mods dialog. Use the `ModIsActive` property if you need to account for that.

### Update
Called on each frame.  
Keep in mind that frame rate varies significantly, so this callback is recommended only to do any custom drawing.

### FixedUpdate
Called on each physics update by Unity.  
This is like `Update`, but independent of frame rate.

### OnGUI
Called when the Unity GUI system is redrawn or receives an input event.  
This is a good time to draw custom GUI overlays and controls.  
Also useful for listening for input events, such as key strokes. Here's an example of a key binding listener:

```cs
if (Event.current.type == EventType.KeyDown) {
	if (KeyBindingDefOf.Misc1.JustPressed) {
		// do things
	}
}
```

### SceneLoaded
Called after a Unity scene change. Receives a `UnityEngine.SceneManagement.Scene` type argument.  
There are two scenes in Rimworld- `Entry` and `Play`, which stand for the menu, and the game itself. Use `Verse.GenScene` to check which scene has been loaded.  
Note, that not everything may be initialized after the scene change, and the game may be in the middle of map loading or generation.

### WorldLoaded
Called after the game has started and the world has been initialized.  
Any maps may not have been initialized at this point.  
This is a good place to get your `UtilityWorldObject`s with the data you store in the save file. See the appropriate wiki page on how to use those.  
This is only called after the game has started, not on the "select landing spot" world map.

### MapComponentsInitializing
Called during the initialization of a map, more exactly during `Verse.Map.ConstructComponents()`. Receives a `Verse.Map` type argument.  
This is a good place for sneaky business and getting access to data that is unavailable after map loading has completed.  
This is right before the map is populated with data from a save file. 

### MapLoaded
Called after map loading and generation is complete and after `Verse.MapDrawer.RegenerateEverythingNow` was executed. Receives a `Verse.Map` type argument.  
This is a good place to run initialization code specific to a game map.  
Note, that this method may be called zero or multiple times after loading a save, depending on how many maps the player has active at the moment.

### Tick
Called during each tick, when a game is loaded. Receives an `int` argument, which is the number of the current tick.  
Will be called even if the player is on the world map and no map is currently loaded.  
Will not be called on the "select landing spot" world map.

### SettingsChanged
Called after the player closes the Mod Settings dialog after changing any setting.  
Note, that the setting changed may belong to another mod.