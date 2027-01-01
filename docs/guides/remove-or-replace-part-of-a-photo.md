# Remove or replace part of a photo

```sh
bin/cw run image.generate.inpaint photo.jpg --mask mask.png -o without.png
bin/cw run image.generate.inpaint photo.jpg --mask mask.png --description "a fried egg" -o egg.png
```

On Windows, use `bin\cw.cmd` instead of `bin/cw`.

The mask is a black and white picture of the same size as the photo: white where something new should go, black where
the photo stays. Any picture editor can make one: paint over the thing on a new layer in white, fill the rest black, and
save it as a PNG. Transparent parts count as black.

Without a description, what is under the white area is removed and the scene goes on, as if it had never been there.
With one, the area shows what it says. Outside the white area and a narrow margin around it, the photo stays exactly as it
was, pixel for pixel.

The first run downloads about 5.2 GB, the same files as for [making a picture from a description](picture-from-description.md).
After that everything stays on your computer.

| Setting | Default | What it changes |
| --- | --- | --- |
| `description` | | What the white area should show. Without it, what was there is removed. |
| `margin` | 8 | How many pixels around the white area may change too, fading into the photo, so that no edge shows. |
| `quality` | `quick` | `fine` takes about twice as long and gets more details right. |
| `seed` | 0 | Another number gives another version. |

RESULTS

## Good to know

- Cover the whole thing, with some room to spare, shadow included. If a piece of it is left outside the white area, the
  model often draws it again.
- The model sees the white area with as much of the photo around it again, drawn with at most about a million pixels. A
  small area in a large photo keeps its detail; a very large area is softer than the rest of the photo.
- The result is marked as edited by AI in its file. Do not pass off a changed photo as a real one, above all when it shows
  a person.
- What your computer needs is in the [other guide](picture-from-description.md#what-it-needs).
