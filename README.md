# clear-and-clean
it is a mod for schodule one to clear grafiti and chandes swere words for others like crap.
# Clean & Clear

Clean & Clear is a MelonLoader mod for Schedule I that automatically replaces selected profanity in supported Unity text and removes graffiti data from local saves.

> [!CAUTION]
> The mod can modify local save data. It creates a `Graffiti.json.bak` backup before replacing the graffiti file, but you should still back up your saves before installing or using this mod.

## Features

- Replaces selected profanity in TextMeshPro text
- Replaces selected profanity in standard Unity UI text
- Clears graffiti save data after loading a scene
- Creates a `.bak` backup of `Graffiti.json` if one does not already exist

## Installation

1. Install a compatible version of [MelonLoader](https://melonloader.co/) for Schedule I.
2. Launch the game once with MelonLoader installed.
3. Download the latest release ZIP or DLL.
4. Place `CleanAndClear.dll` in the game's `Mods` folder.
5. Start the game.
6. Check the MelonLoader console/log to confirm:
   - `Clean & Clear loaded!`
   - `Dialogue scanning enabled.`
   - `Graffiti cleaning enabled.`

## Compatibility

- Game: Schedule I
- Mod loader: MelonLoader
- Source version: 1.1.0
- Version-specific game save format: `0.4.7`

Compatibility may change as Schedule I and MelonLoader receive updates.

## Save data behavior

When a scene loads, the mod searches for `Graffiti.json` beneath the Schedule I save directory:

```text
%USERPROFILE%\AppData\LocalLow\TVGS\Schedule I\Saves
```

For each matching file, it:

1. Creates `Graffiti.json.bak` if no backup exists
2. Replaces `Graffiti.json` with empty graffiti data
3. Logs the cleared save location

To restore your graffiti manually, replace `Graffiti.json` with `Graffiti.json.bak`.

## Building from source

1. Open the project in Visual Studio or another C# IDE.
2. Add references to the MelonLoader, Harmony, Unity, and TextMeshPro assemblies used by your Schedule I installation.
3. Build the project.
4. Copy the resulting DLL into the game's `Mods` folder.

Do not upload or distribute proprietary game assemblies.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
