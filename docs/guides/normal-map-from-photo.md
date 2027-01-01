# Make a normal map from a photo

```sh
bin/cw run image.analyze.normals room.jpg -o room-normal.png
```

On Windows, use `bin\cw.cmd` instead of `bin/cw`.

A normal map says for every point which way the surface faces. With it, a game engine, Blender or a
compositing program can light a photo again from another side. Blue faces you, red faces right and
green faces up. The map is as large as the photo, and see-through parts stay see-through.

| Setting | Default | What it changes |
| --- | --- | --- |
| `detail` | normal | `fine` shows smaller shapes, with a little more noise. It takes about twice as long. |
| `green` | up | `up` for Blender, Unity and Godot, `down` for Unreal and other DirectX programs. |

Load the map as data, not as colour: "Non-Color" in Blender, "Normal map" in Unity.

The first run downloads a model of about 415 MB. After that everything stays on your computer.

For a flat texture such as bricks or cloth, use `material.texture.maps`. It finds the small bumps,
which this does not.
