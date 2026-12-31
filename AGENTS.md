# Laptop: notes for AI agents

One adjustable laptop computer for Blender, thick and square like those of about 2005. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Laptop.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Laptop.blend", link=False) as (src, dst):
    dst.objects = ["Laptop"]
laptop = dst.objects[0]
bpy.context.scene.collection.objects.link(laptop)

modifier = laptop.modifiers["Laptop"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Open"]).value = 2.1
laptop.update_tag()
```

## What to rely on

- **Origin:** under the middle of the base. The keyboard is towards -Y, and the hinge towards +Y.
- **Open** is an angle in radians: 0 is shut and 1.88 is a normal working angle.
- **Material slots:** `Case`, `Deck`, `Keys`, `Screen`, `Lid`, `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The screen's map** is laid flat, in metres, and starts at the middle of the laptop.
- **There's no charger.**

## Change it

The script is `laptop/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it shut, open and leaning back, and close up on the keys, at all three detail levels.
