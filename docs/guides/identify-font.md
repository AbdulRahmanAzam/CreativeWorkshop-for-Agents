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

- **Score above 0.5:** very likely the font, or one that looks the same.
- **Low scores:** the font is probably not one of them. The names are then the nearest free alternatives, for
  example Anton for Impact.

| Setting | Default | What it changes |
| --- | --- | --- |
| `most` | 5 | How many fonts to name. |

## Get a good result

- Cut the picture to the lettering, and to one font. A headline and its small print are often in two.
- One clear word is enough. More words make the answer surer.
- Large, level letters in one colour do best.

## What it cannot do

- It knows Latin letters only.
- It names the family, such as Lato, and not the weight, such as Lato Bold.
- It does not know fonts that came out after early 2024, or fonts you have to buy.
- Some families share their Latin letters, so a twin can be named first. Look at the whole list.
