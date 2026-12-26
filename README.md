# Inkwell Nonograms

Picture logic puzzles inked by hand. Use the number clues to fill the grid and uncover a drawing.

**Live site:** https://vadym-rogynskyi.github.io/inkwell-nonograms/

![Screenshot of Inkwell Nonograms](cover.jpg)

## What it does

- Twelve hand-drawn pictures from 5×5 to 15×15
- Endless random puzzles checked to have one logical solution
- Drag to ink or cross out whole runs
- Hints, mistake check and best times
- Ink that bleeds into the paper when you finish

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
