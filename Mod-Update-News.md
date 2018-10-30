The library allows mods to create short update news items to displayed to the player. Each item is tied to a specific version of the mod and is displayed only once.  
News items from different mods are displayed together in the "New Mod Features" dialog that appears after a map has been loaded. [Example](http://i.imgur.com/0k6igKb.png).  
News item content supports [Unity rich text](https://docs.unity3d.com/Manual/StyledText.html), has some basic formatting options and can contain images.

All available news items for loaded mods can be viewed with a button in the Mod Settings dialog.

## Recommended usage
The purpose of the update news system is to allow mods to highlight major new features that could otherwise go unnoticed by the player.

The easiest way to decide whether a recent change in your mod should be highlighted in a news item is considering the change from the perspective of the average player.  
Generally, only significant additions to their favorite mods are of interest to them, and they are likely to just hit the "Close" button if they run into a blob of text.
To best capture the attention of the player, it's a good idea to trim the text content down to a bare minimum and include relevant images, if possible.

## Requirements
For a news item to be properly detected and displayed, two conditions must be satisfied:
* Your mod must have a class that extends `ModBase` and overrides the `ModIdentifier` field. That mod identifier must match the one in the XML Def.
* **OR** specify the folder name your mod is loaded from as your `modIdentifier`. In this case you will also have to provide a `Version.xml` file (see below). With this approach even mods without any dll files can provide update news to players.
* The version of your assembly must match or exceed the version specified in your news item. If you choose not to increment the version of your assembly, you can specify the current version of your mod using the `overrideVersion` field in the `Version.xml` file, as explained in the [HugsLibChecker readme](https://github.com/UnlimitedHugs/RimworldHugsLibChecker/blob/master/README.md).

## Example
News items are added by creating an XML file that contains defs of the `UpdateFeatureDef` type.
Here's an example of a `ModName/Defs/UpdateFeatureDefs/UpdateFeatures.xml` file that creates news items for two different versions of a mod:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
	<HugsLib.UpdateFeatureDef Abstract="true" Name="UpdateFeatureBase">
		<modNameReadable>Mod Name</modNameReadable>
		<modIdentifier>ModName</modIdentifier>
		<linkUrl>https://ludeon.com/forums/index.php?topic=17218</linkUrl>
	</HugsLib.UpdateFeatureDef>
	
	<HugsLib.UpdateFeatureDef ParentName="UpdateFeatureBase">
		<defName>ModName_1_1_0</defName>
		<assemblyVersion>1.1.0</assemblyVersion>
		<content>A basic news item with text content only.</content>
	</HugsLib.UpdateFeatureDef>
	
	<HugsLib.UpdateFeatureDef ParentName="UpdateFeatureBase">
		<defName>ModName_1_2_0</defName>
		<assemblyVersion>1.2.0</assemblyVersion>
		<content>First paragraph.|img:Things/Item/Meal/Fine,Things/Item/Meal/Lavish,Things/Item/Meal/Simple|caption:This is a caption.|Another paragraph with &lt;b&gt;rich text&lt;/b&gt;.</content>
	</HugsLib.UpdateFeatureDef>
</Defs>
```

When entering the game, the news dialog should look [something like this](http://i.imgur.com/dGDhfVG.png).

`defName`: The news Defs still require unique names to work, even though they are not used by the system.  
`modIdentifier`: The `ModIdentifier` of your `ModBase` class, or the name of the folder your mod is loaded from.  
`modNameReadable`: The name of the mod, as it will be displayed in the news dialog.  
`linkUrl`: An optional link to your mod's forum or workshop page.  
`assemblyVersion`: The minimum version of your mod that will trigger this news item to be displayed.  
`content`: The text of your news item. Can contain additional formatting markers (see below). When adding rich text tags, encode tags using [HTML Entities](http://www.w3schools.com/html/html_entities.asp) or enclose the whole text with a [CDATA](https://www.w3.org/TR/REC-xml/#sec-cdata-sect).

## Formatting options
Adding formatting markers to news item text allows to insert images and add captions for them. The system is fairly rudimentary, but in conjunction with rich text should be all that is needed to get the point across to the player.

### Pipe character (**|**)
The pipe is the delimiter that starts a new section- a paragraph, a sequence of images or an image caption.  
Paragraph example: `One|Two|Three`

### Image sequence (img:)
The pipe character immediately followed by `img:` and an image resource name will insert an image into the text.  
This can be an image from your own mod's Textures folder, or a texture from the base game. When using your own images, the path is relative to your Textures folder. The extension of the file should not be included.  
Several images can be displayed in a horizontal sequence by separating their name with a comma.  
Example: `img:imgOne,imgTwo,imgThree`

Images are displayed at full size and are loaded by the game only once the news dialog opens. This makes it possible for mods to include images that are used exclusively in news items without adding to the game load time or memory footprint.

### Image caption (caption:)
The pipe character immediately followed by `caption:` allows to append a block of text to the right side of an image or image sequence. The text will be aligned vertically to the image, and the height of the block will be limited by the height of the image.  
Example: `img:imageName|caption:This is a caption.`