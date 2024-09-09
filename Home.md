Welcome to the Subworld Library wiki!

# Getting Started
Simply open your mod's build.txt, and add `modReferences = SubworldLibrary`.

It is highly recommended that you also download [SubworldLibrary.dll](https://github.com/jjohnsnaill/SubworldLibrary/blob/master/SubworldLibrary.dll) and [SubworldLibrary.xml](https://github.com/jjohnsnaill/SubworldLibrary/blob/master/SubworldLibrary.xml). These let you reference Subworld Library and view its documentation in your IDE.  
Visual Studio: right-click on `Dependencies` in your project, click on `Add Project Reference...`, then `Browse...`, select the dll, and click `OK`. The xml will be detected automatically if it's in the same location as the dll.

# Creating Subworlds
Classes that derive from `Subworld` are automatically registered as subworlds. Below is a list of fields and methods that can be overridden.

<table>
<tr><td>Width</td><td>The subworld's width.</td></tr>
<tr><td>Height</td><td>The subworld's height.</td></tr>
<tr><td>Tasks</td><td>The subworld's generation tasks.</td></tr>
<tr><td>ShouldSave</td><td>Whether the subworld should save or not. Default: false</td></tr>
<tr><td>NoPlayerSaving</td><td>Reverts changes to players when they leave the subworld. Default: false</td></tr>
<tr><td>NormalUpdates</td><td>Completely disables vanilla world updating in the subworld. <b>Do not enable unless you are replicating a standard world!</b> Default: false</td></tr>
<tr><td>OnEnter()</td><td>Called when entering a subworld. Before this is called, <code>noReturn</code> and <code>hideUnderworld</code> are reset.</td></tr>
<tr><td>OnLoad()</td><td>Called after the subworld generates or loads from file.</td></tr>
<tr><td>OnExit()</td><td>Called when exiting a subworld. After this is called, <code>noReturn</code> and <code>hideUnderworld</code> are reset.</td></tr>
<tr><td>OnUnload()</td><td>Called while leaving the subworld, before a different world generates or loads from file.</td></tr>
<tr><td>DrawMenu()</td><td>Called by <code>DrawSetup</code> to draw the subworld's loading menu. Defaults to text on a black background.

```cs
Main.spriteBatch.DrawString(FontAssets.DeathText.Value, Main.statusText, new Vector2(Main.screenWidth, Main.screenHeight) / 2 - FontAssets.DeathText.Value.MeasureString(Main.statusText) / 2, Color.White);
```
</td></tr>
<tr><td>DrawSetup()</td><td>Corrects zoom and clears the screen, then calls DrawMenu and draws the cursor.

```cs
PlayerInput.SetZoom_Unscaled();
Main.instance.GraphicsDevice.Clear(Color.Black);
Main.spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend, SamplerState.LinearClamp, DepthStencilState.None, Main.Rasterizer, null, Main.UIScaleMatrix);
DrawMenu(gameTime);
Main.DrawCursor(Main.DrawThickCursor());
Main.spriteBatch.End();
```
</td></tr>
<tr><td>GetLight()</td><td>Controls how a tile in the subworld is lit. Return true to disable vanilla behaviour. Default: false

```cs
// Gives water a blue glow.
if (tile.LiquidType == LiquidID.Water && tile.LiquidAmount > 0)
{
	color.Z = tile.LiquidAmount / 255f; // The result of integer division is rounded down, so one of the numbers must be a float
}
return false;
```
</td></tr>
</table>

## Naming a Subworld
Typically, a subworld's name is seen in Multiplayer, and is set with the following localization key: `SubworldName.[subworld class]` (e.g. `SubworldName.ExampleSubworld`)

# Entering and Exiting a Subworld
To enter a subworld, call `SubworldSystem.Enter<T>()`, where `T` is the subworld's class.  
To exit a subworld, call `SubworldSystem.Exit()`.

To enter another mod's subworld:  
If the mod is a dependency, call `SubworldSystem.Enter<T>()`.  
If the mod is not a dependency, call `SubworldSystem.Enter(string)`, where `string` is the mod's ID, followed by `/`, followed by the subworld's ID (e.g. `"ExampleMod/ExampleSubworld"`).

# SubworldSystem
<table>
<tr><td><b>Current</b></td><td>The current subworld.</td></tr>
<tr><td><b>IsActive(string)</b></td><td>Returns true if the current subworld's ID matches the specified ID.</td></tr>
<tr><td><b>IsActive&lt;T&gt;()</b></td><td>Where <code>T</code> is the subworld's class. Returns true if the specified subworld is active.</td></tr>
<tr><td><b>AnyActive(Mod)</b></td><td>Returns true if the current subworld is from the specified mod.</td></tr>
<tr><td><b>AnyActive&lt;T&gt;()</b></td><td>Where <code>T</code> is the mod's class. Returns true if the current subworld is from the specified mod.</td></tr>
<tr><td><b>noReturn</b></td><td>Hides the Return button. Its value is reset before <code>OnEnter</code> is called, and after <code>OnExit</code> is called.

```cs
public override void OnEnter()
{
	SubworldSystem.noReturn = true;
}
```
</td></tr>
<tr><td><b>hideUnderworld</b></td><td>Hides the Underworld background. Its value is reset before <code>OnEnter</code> is called, and after <code>OnExit</code> is called.

```cs
public override void OnEnter()
{
	SubworldSystem.hideUnderworld = false;
}
```
</td></tr>
</table>

# Examples

## Basic Subworld
```cs
public class ExampleSubworld : Subworld
{
	public override int Width => 1000;
	public override int Height => 1000;

	public override bool ShouldSave => false;
	public override bool NoPlayerSaving => true;

	public override List<GenPass> Tasks => new List<GenPass>()
	{
		new ExampleGenPass()
	};

	// Sets the time to the middle of the day whenever the subworld loads
	public override void OnLoad()
	{
		Main.dayTime = true;
		Main.time = 27000;
	}
}
```

```cs
public class ExampleGenPass : GenPass
{
	//TODO: remove this once tML changes generation passes
	public ExampleGenPass() : base("Terrain", 1) { }

	protected override void ApplyPass(GenerationProgress progress, GameConfiguration configuration)
	{
		progress.Message = "Generating terrain"; // Sets the text displayed for this pass
		Main.worldSurface = Main.maxTilesY - 42; // Hides the underground layer just out of bounds
		Main.rockLayer = Main.maxTilesY; // Hides the cavern layer way out of bounds
		for (int i = 0; i < Main.maxTilesX; i++)
		{
			for (int j = 0; j < Main.maxTilesY; j++)
			{
				progress.Set((j + i * Main.maxTilesY) / (float)(Main.maxTilesX * Main.maxTilesY)); // Controls the progress bar, should only be set between 0f and 1f
				Tile tile = Main.tile[i, j];
				tile.HasTile = true;
				tile.TileType = TileID.Dirt;
			}
		}
	}
}
```

## Updating Subworlds
This example shows how to update mechanisms, tile entities and liquid in subworlds that don't update normally.

```cs
public class UpdateSubworldSystem : ModSystem
{
	public override void PreUpdateWorld()
	{
		if (SubworldSystem.IsActive<ExampleSubworld>())
		{
			// Update mechanisms
			Wiring.UpdateMech();

			// Update tile entities
			TileEntity.UpdateStart();
			foreach (TileEntity te in TileEntity.ByID.Values)
			{
				te.Update();
			}
			TileEntity.UpdateEnd();

			// Update liquid
			if (++Liquid.skipCount > 1)
			{
				Liquid.UpdateLiquid();
				Liquid.skipCount = 0;
			}
		}
	}
}
```

## Setting a subworld's seed
By default, subworlds inherit the seed of the main world. This behaviour can be overridden by calling `Main.ActiveWorldFileData.SetSeed` in the subworld's first GenPass.
```cs
public override List<GenPass> Tasks => new List<GenPass>()
{
	new SeedGenPass(),
	new ExampleGenPass()
	// other passes
};
```

```cs
public class SeedGenPass : GenPass
{
	//TODO: remove this once tML changes generation passes
	public SeedGenPass() : base("Set Seed", 0.01f) { }

	protected override void ApplyPass(GenerationProgress progress, GameConfiguration configuration)
	{
		progress.Message = "Setting subworld seed"; // Sets the text displayed for this pass
		Main.ActiveWorldFileData.SetSeedToRandom(); // Randomizes the subworld seed
		//Main.ActiveWorldFileData.SetSeed(100.ToString()); // Sets the subworld seed to 100

		// You can do other things in this pass as long as they don't make RNG calls! Having specific passes is cleaner though.
	}
}
```

## Replicating standard worlds
```cs
public class StandardWorldGenPass : GenPass
{
	//TODO: remove this once tML changes generation passes
	public StandardWorldGenPass() : base("Standard World", 100) { }

	protected override void ApplyPass(GenerationProgress progress, GameConfiguration configuration)
	{
		GenerationProgress cache = WorldGenerator.CurrentGenerationProgress; // Cache generation progress...
		WorldGen.GenerateWorld(Main.ActiveWorldFileData.Seed);
		WorldGenerator.CurrentGenerationProgress = cache; // ...because GenerateWorld sets it to null when it ends, and it must be set back
	}
}
```