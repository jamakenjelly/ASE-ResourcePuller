# ASE-ResourcePuller

Create a "pull" folder in a structure's inventory (ARK's own "New Folder" button), drop a blueprint/engram in it, then use /p <amount> - it pulls the raw resources needed to craft that many from nearby owned structures and tamed dinos into whichever structure you're currently accessing.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Enables the plugin.
- `DebugMode`: Logs extra detail. Actual pulls always log regardless of this - see LogUses below.
- `PullFolderName`: Name of the custom inventory folder you create yourself (a real vanilla ARK custom inventory folder, via its own "New Folder" button - not S+, and not auto-created). Drop a blueprint/engram in here for /p to read.
- `RangeUnits`: How far (Unreal units) around the target structure the nearby- source scan reaches, and how far the look-at fallback searches. A standard ARK foundation is ~300 units per side, so 6300 units is roughly a...
- `LookConeDegrees`: How narrow a cone around the player's exact look direction counts as "looking at" a container - only used as a fallback when nothing is currently open (see the /p description above). No line-of- sight/obstruction...
- `CooldownSeconds`: Minimum seconds between uses by the same player.
- `OnlyOwnTribe`: Only your own tribe's containers/dinos can be targeted or pulled from.
- `PullFromDinos`: Also pulls from owned tamed dinos' inventories (any dino with an inventory) within range, not just structures.
- `LogUses`: Logs every successful pull (steam ID, items, amount).
- `GiveBlueprintCommand`: Chat command for /bp (see above) - restricted to admins by default (GiveBlueprintRequireAdmin) since it's equivalent to a scoped GFI.
- `MaxCraftsPerPull`: Upper bound on how many complete crafts a single /p can pull, no matter how large a number the player types ("/p 1000" becomes "/p 20"). A high-quality blueprint's real per-craft cost can be enormous - a live example...
- `ExcludedSourceNameFragments`: Whole structure types never pulled FROM at all (any resource, p or named-recipe-command alike) - plain case-insensitive substrings matched against the source's full class name, not exact class names. Deliberately...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/ResourcePuller/` and run `plugins.load ResourcePuller` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
