# Laptop

One adjustable laptop computer for Blender, thick and square like those of about 2005.

![A silver and black laptop, open, with a shut one beside it](images/preview.jpg)

- **It folds:** from shut to leaning right back
- **Every key is modelled,** with a touchpad, two buttons, ports, a disc drive, feet and hinges
- **No brand and no letters:** the keys and screen are blank
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Laptop.blend`, or append the **Laptop** object to your scene. Select it and change the settings in its **Laptop** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Case**, **Deck**, **Keys** and **Lid** go with [Plastic](https://github.com/StoryUniverseStudio/plastic), **Screen** with [Screen](https://github.com/StoryUniverseStudio/screen), and **Metal** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It sits on the table, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width | Side to side |
| Depth | Front to back |
| Thickness | Without the lid |
| Open | 0 is shut |
| Lid thickness | The screen half |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Case, Deck, Keys, Screen, Lid, Metal | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Laptop | 335 mm × 351 mm × 290 mm | Open |
| Laptop shut | 335 mm × 273 mm × 46 mm | Closed |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It follows the shape of 15 inch laptops of the time: thick, with a nearly square screen. The sizes are estimates, and it isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic), [Screen](https://github.com/StoryUniverseStudio/screen) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
