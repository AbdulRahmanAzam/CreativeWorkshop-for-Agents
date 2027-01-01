# Turn a picture of a formula into LaTeX

```sh
bin/cw run document.ocr.formula homework.jpg -o homework.tex
```

On Windows, use `bin\cw.cmd` instead of `bin/cw`.

This reads printed and handwritten formulas from a screenshot, a scan or a photo. The first run
downloads a model of about 320 MB. After that everything stays on your computer.

| Setting | Default | What it changes |
| --- | --- | --- |
| `around` | nothing | `dollars` writes `$...$`, for a formula in a sentence of LaTeX or Markdown. `display` writes `\[...\]`, for one on its own line. |

## Get a good result

- Cut the picture to one formula, or to a few lines that belong together. Words around it are read as
  part of the formula.
- Hold the camera straight above the paper, in even light. Dark screens and blackboards work too.
- Always compare the result with the picture. Signs that were hard to read are named in a warning, but
  not every mistake is noticed.

To compare, draw the result again:

```sh
bin/cw run design.typeset.math homework.tex -o homework.svg
```
