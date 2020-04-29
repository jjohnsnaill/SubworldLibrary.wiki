Welcome to the Subworld Library wiki!

# Getting Started

To begin using Subworld Library, simply open your mod's build.txt, and add `modReferences = SubworldLibrary`. `weakReferences` also works, but you'll most likely want your mod to depend on the library.

It is highly recommended that you also download [SubworldLibrary.dll](https://github.com/jjohnsnaill/SubworldLibrary/blob/master/SubworldLibrary.dll) and [SubworldLibrary.xml](https://github.com/jjohnsnaill/SubworldLibrary/blob/master/SubworldLibrary.xml). These will allow you to reference Subworld Library and view its documentation in Visual Studio.

To do this, right-click on `Dependencies` in your project, click on `Add Reference...`, then `Browse...`, select the dll, and click `OK`. The xml will be detected automatically if it's in the same location as the dll.

# Creating a Subworld

Classes that derive from `Subworld` are automatically registered as subworlds. Below is a list of fields that can be overridden. Fields that are required are marked in **bold.**

| Field | Description |
| --- | --- |
| **width** | The subworld's width. Cannot be above 8400. |
| **height** | The subworld's height. Cannot be above 2400. |
| **tasks** | A list of the subworld's generation tasks. |
| Load() | Called after the subworld has generated or loaded from file. |
| Unload() | Called when exiting the subworld. |
| modWorld | Only the specified ModWorld can update inside the subworld. If set to null, any ModWorld can update. Default: null |
| saveSubworld | Whether the subworld should save or not. Default: false |
| disablePlayerSaving | Disables player saving while in the subworld. Default: false |
| saveModData | Whether ModWorld data should save with the subworld or not. if modWorld is not set to null, only the specified ModWorld's data will save. Default: false |
| noWorldUpdate | Completely disables vanilla world updating in the subworld. Default: true |
| loadingUI | Change this to your own UserInterface if you want the subworld's custom UI to persist after the subworld loads/unloads. Default: Main.MenuUI |
| loadingUIState | Change this if you want the subworld to have a custom loading/unloading UI, instead of the default (UIDefaultSubworldLoad). |
| votingUI | Change this if you want the subworld to have a custom voting UI, instead of the default (UIDefaultVoting). |
| votingDuration | How long voting to enter or leave the subworld lasts. Default: 1800 (30 seconds) |
| OnVotedFor() | Called on the server when the subworld is voted for. If overridden, it is no longer immediately entered. Useful for making something like a pre-enter animation. |

# Entering and Exiting a Subworld

Entering a subworld is as simple as calling `Subworld.Enter("<mod name>_<subworld name>")`, or `Subworld.Enter<subworld class>()`. Exiting a subworld is even simpler; just call `Subworld.Exit()`.

`Enter` works even while already in a subworld. Saving and exiting will always bring you back to the main world, however.

In Multiplayer, calling `Enter` client-side forwards the request to the server. Always call it server-side if that's an option.

# Helpful fields and methods

| Field/Method | Description |
| --- | --- |
| Subworld.IsActive(string) | Returns true if the current subworld's ID matches the specified ID. |
| Subworld.IsActive\<T\>() | Replace T with your Subworld class. Returns true if the specified subworld is currently active. |
| Subworld.AnyActive(Mod) | Returns true if the current subworld is from the specified mod. |
| Subworld.AnyActive\<T\>() | Replace T with your Mod class. Takes a type instead of an instance. |
| SLWorld.subworld | Whether the current world is a subworld or not. **Do not modify!** |
| SLWorld.currentSubworld | The current subworld. Always check if SLWorld.subworld is true first! |
| SLWorld.progress | The generation progress of the current subworld, or null if there's no generation going on. |
| SLWorld.drawUnderworldBackground | Whether the Underworld background should draw or not. |
| SLWorld.drawMenu | Whether the main menu should draw or not. |
| SLWorld.noReturn | Whether the Save & Exit button should be visible or not. |
| Subworld.VoteFor/Against | Casts a vote, and closes the UI. Use this if you're using a custom voting UI. |

# Available Mod.Call commands

Use these if weak-referencing Subworld Library (or not referencing it at all). If something goes wrong, `null` is returned.

| Command | Parameters | Returns |
| --- | --- | --- |
| "Register" | `Mod mod` `string name` `int width` `int height` `List<GenPass> tasks` `Action load = null` `Action unload = null` `ModWorld modWorld = null` `bool saveSubworld = false` `bool disablePlayerSaving = false` `bool saveModData = false` `bool noWorldUpdate = true` `UserInterface loadingUI = null` `Func<UIState> loadingUIState = null` `Func<UIState> votingUI = null` `ushort votingDuration = 1800` `Action onVotedFor = null` | `string id` |
| "Enter" | `string id` | `true` |
| "Exit" || `true` |
| "IsActive" | `string id` | `bool` |
| "AnyActive" | `Mod mod` | `bool` |
| "DrawMenu" | `bool` (optional) | `SLWorld.drawMenu` |
| "DrawUnderworldBackground" | `bool` (optional) | `SLWorld.drawUnderworldBackground` |

# Examples

```
public class Test : Subworld
{
	public override int width => 1000;
	public override int height => 1000;

	public override ModWorld modWorld => ModContent.GetInstance<your modworld here>();

	public override bool saveSubworld => false;
	public override bool disablePlayerSaving => true;
	public override bool saveModData => false;

	public override List<GenPass> tasks => new List<GenPass>()
	{
		new SubworldGenPass(progress =>
		{
			progress.Message = "Loading"; //Sets the text above the worldgen progress bar
			Main.worldSurface = Main.maxTilesY - 42; //Hides the underground layer just out of bounds
			Main.rockLayer = Main.maxTilesY; //Hides the cavern layer way out of bounds
			for (int i = 0; i < Main.maxTilesX; i++)
			{
				for (int j = 0; j < Main.maxTilesY; j++)
				{
					progress.Set((j + i * Main.maxTilesY) / (float)(Main.maxTilesX * Main.maxTilesY)); //Controls the progress bar, should only be set between 0f and 1f
					Main.tile[i, j].active(true);
					Main.tile[i, j].type = TileID.Stone;
				}
			}
		})
	};
}