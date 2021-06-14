This page is a how-to for those unfamiliar with fixing mod problems.

_Help me to help you!_ If you've gone through these steps first, it makes it a lot easier for me to help fix your issue.

## Contents
- **[[Troubleshooting 101|Troubleshooting#troubleshooting-101]]**: Start here!
- **[[Tips and Tricks|Troubleshooting#tips-and-tricks]]**: Useful techniques for tracking down problems
- **[[Crash Report Cheat Sheet|Troubleshooting#crash-report-cheat-sheet]]**: How to read a crash report and which bits are important

***

## Troubleshooting 101

Whenever you encounter a problem with Wizardry, do these first:

#### 1. Check for updates
For Wizardry plus any addons you have installed, check that you're running the latest mod version for the Minecraft version you are playing, and update them if necessary.

#### 2. Check existing issues
Go to the [issue tracker](https://github.com/Electroblob77/Wizardry/issues) and try searching for things related to your issue. For example, if something went wrong when you cast the _possession_ spell, try searching for 'possession' and see what comes up. If you find an existing open issue that matches your problem, then feel free to add a comment with any extra information you might have.

#### 3. Try to reproduce the issue

## Tips and Tricks

### Start afresh

If it's not obvious whether the problem is caused by Wizardry alone or if it's a compatibility issue with other mods, the easiest way to check is to make a fresh installation in a new game directory with just Forge and Wizardry (and any addons, if they are relevant to the problem). Create a new world and then try to reproduce the issue.

If you can't reproduce the issue, it's likely to be a compatibility problem (see below). If not, it's probably a bug with Wizardry itself.

### Narrow it down

Think you have a compatibility issue, but not sure which other mod is causing it? Try the following:

1. Find 
2. 

## Crash Report Cheat Sheet

### Filename
Crash reports are plain text (.txt) files with names that start with `crash-` and contain the date and time the crash happened and whether it happened on the client or server side. They are stored in the `crash-reports` folder inside your game directory.

Example filename:

`crash-2021-01-31_20.16.21-client.txt`

This crash happened at 8:16 pm on 31st January 2021, and the crash occurred in client-side code.

### Header section
Contains a title, randomised splash text, timestamp and general description.

Example:
```
---- Minecraft Crash Report ----
// Surprise! Haha. Well, this is awkward.

Time: M/DD/YY H:MM AM/PM
Description: Unexpected error
```
The first two lines are unimportant. The timestamp simply tells you when the crash occurred.

The description gives a very basic overview of what was happening when the error occurred. The main ones are:
- `Ticking entity`: The crash happened while updating an entity (basically anything that moves - mobs, xp orbs, etc.) in the game world
- `Ticking player`: As above, but for players
- `Ticking block entity`: As above, but for tile entities (container blocks - chests, furnaces, etc.)
- `Ticking world` or `Server tick loop`: Something happened while updating the world in general
- `Rendering ___` or `Tessellating ___`: The crash happened while drawing something in the world or on-screen
- `Updating screen events`: Something related to GUIs
- `Saving ___ NBT` or `Loading ___ NBT`: The crash happened while saving or loading a world or chunk
- `Initializing game` or `There was a severe problem during mod loading...`: The crash happened during game startup
- `Unexpected error`: Anything else

### Stacktrace
The main part of the crash report.

Example:
```
java.lang.NullPointerException: Unexpected error
	at electroblob.wizardry.util.SpellModifiers.combine(SpellModifiers.java:82)
	at electroblob.wizardry.item.ItemWizardArmour.onSpellCastPreEvent(ItemWizardArmour.java:359)
... etc.
```

The first line tells you the specific type of error followed by a short description message (often the same as the general description from earlier). Some types usually indicate certain kinds of problem:
- `NoSuchFieldError`, `NoSuchMethodError` and `NoClassDefFoundError` usually indicate out-of-date mods or addons. On a dedicated server, these can occasionally be caused by mistakes in the code.
- `JSONSyntaxException` indicates there is something wrong with the JSON files (usually a missing bracket or comma), i.e. recipes, advancements, spell properties and so on - usually the description message will give more details.
- `OutOfMemoryError` indicates that the game has run out of memory (RAM) - contrary to popular belief, allocating more RAM will **not** fix this issue! It is almost always an mistake in the code. Usually this error is preceded by large amounts of lag - _LagGoggles_ (see below) can really help with diagnosing this.
- `StackOverflowError` indicates that something has caused an infinite loop, usually two mods triggering each other's event handlers repeatedly. The stacktrace following this error type normally repeats itself many times.

Sometimes you get a second line starting with `Caused by:`, this indicates the underlying error that caused the first one.

The following list of indented lines mostly starting with `at` are called the _stacktrace_. This shows the path through the code (in reverse order) that led to the error. Each of these lines refers to a specific line in the code. For example, the line:
`at electroblob.wizardry.util.SpellModifiers.combine(SpellModifiers.java:82)`
refers to the `combine` method in the `SpellModifiers` class, which is located in the package (folder) `electroblob.wizardry.util`. The part in brackets gives the line number within that file, which in this case is line 82.

### Walkthrough
Pretty much a repeat of the previous section.

Example:
```
A detailed walkthrough of the error, its code path and all known details is as follows:
---------------------------------------------------------------------------------------

-- Head --
Thread: Client thread
Stacktrace:
	at electroblob.wizardry.util.SpellModifiers.combine(SpellModifiers.java:82)
	at electroblob.wizardry.item.ItemWizardArmour.onSpellCastPreEvent(ItemWizardArmour.java:359)
... etc.
```

The only useful line here is the one starting with `Thread:`. Minecraft runs several processes at once, and this line tells you which one crashed. This indicates whether the crash happened on the client or server side, and will also tell you if it was related to networking.

### Level Details
Gives information about the world at the time of the crash.

Example:
```
-- Affected level --
Details:
	Level name: MpServer
	All players: 1 total; [EntityPlayerSP['Player677'/2068, l='MpServer', x=402.01, y=64.00, z=368.02]]
	Chunk stats: MultiplayerChunkCache: 289, 289
... etc.
```

There is lots of potentially useful information in here, including the world seed, the number and location of loaded entities, the in-world time and weather, and so on.

### System Details
Gives information about your computer and Minecraft setup (don't worry, it's not sensitive info).

Example:
```
-- System Details --
Details:
	Minecraft Version: 1.12.2
	Operating System: Windows 10 (amd64) version 10.0
	Java Version: 1.8.0_191, Oracle Corporation
... etc.
```

Again, there is lots of potentially useful information here. Probably the most useful part is the table of loaded mods, which gives the mod ID and version for every mod that was loaded when the crash happened. It is near the end and looks like the following example:

```
| State  | ID                  | Version      | Source                           | Signature |
|:------ |:------------------- |:------------ |:-------------------------------- |:--------- |
| LCHIJA | minecraft           | 1.12.2       | minecraft.jar                    | None      |
| LCHIJA | mcp                 | 9.42         | minecraft.jar                    | None      |
| LCHIJA | FML                 | 8.0.99.99    | forgeSrc-1.12.2-14.23.5.2847.jar | None      |
| LCHIJA | forge               | 14.23.5.2847 | forgeSrc-1.12.2-14.23.5.2847.jar | None      |
| LCHIJA | baubles             | 1.5.2        | Baubles-1.12.jar                 | None      |
| LCHIJA | antiqueatlas        | 4.6.3        | antiqueatlas-1.12.2.jar          | None      |
| LCHIJA | jei                 | 4.15.0.291   | jei_1.12.2-4.15.0.291.jar        | None      |
| LCHIJA | ebwizardry          | 4.3.3        | 1.12.2_main                      | None      |
| LCHIJA | antiqueatlasoverlay | 1.2          | antiqueatlas-1.12.2.jar          | None      |
```

## Useful Tools and Resources

[coming soon]