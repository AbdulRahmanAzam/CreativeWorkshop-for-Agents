# Find out which font is in a picture

```sh
bin/cw run image.analyze.font-identify poster.png -o fonts.json
```

On Windows, use `bin\cw.cmd` instead of `bin/cw`.

The answer names the likeliest fonts of Google Fonts, all open and free to use:

```json
{
  "fonts": [
    { "font": "Bangers", "kind": "display", "score": 0.86, "link": "https://fonts.google.com/specimen/Bangers" },
    ...
  ]
}
```

The first run downloads a model of about 64 MB. After that everything stays on your computer.

- **Score above 0.8:** nearly always the font.
- **From 0.3 to 0.8:** the first name is right about three times in four. The right one is often further down the list.
- **Below 0.3:** a guess. When the font is not one of Google's, these are the nearest free alternatives, for
  example Anton for Impact.

| Setting | Default | What it changes |
| --- | --- | --- |
| `most` | 5 | How many fonts to name. |

## Get a good result

- Cut the picture to the lettering, and to one font. Otherwise the largest lettering counts.
- On a photo, leave out everything but the lettering. The picture is then read as it is, and a warning says so.
- One clear word is enough. More words make the answer surer.
- Large, level letters in one colour do best. Outlined letters and ones below 20 pixels are often read wrong.

## What it cannot do

- It knows Latin letters only.
- It names the family, such as Lato, and not the weight, such as Lato Bold.
- It does not know fonts that came out after early 2024, or fonts you have to buy.
- Some families share their Latin letters, so a twin can be named first. Look at the whole list.
