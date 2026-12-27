# I love you

An interactive love story in the browser. Plain HTML and WebGL2, no build step and no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Put it online with GitHub Pages

1. Push these files to the root of a repository.
2. Go to **Settings > Pages**.
3. Set the source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site appears at `https://<username>.github.io/<repo>/` after a minute or two.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole experience: page, shaders, camera and story |
| `data.js` | Images, rose footage, font and music, stored as base64 |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Change the words

Search `index.html` for `the story: change any line here`. Below it:

- `OPENING`: the first line
- `STOPS`: each stop, with its day number, the words in the sky and the narration
- `MOON0`, `MOON5`, `MOON6`: the moon lines
- `CRANE`, `FIVE`, `US`, `FINALE`: the ending

`NAMES`, `START` and `REVEAL` are just above it. Months count from 0, so January is `0`.

The font in `data.js` only contains the letters used for the names and the words in the sky. New letters there fall back to a system font.

## Credits

- Solo violin and cello: VSCO 2 Community Edition (CC0)
- Piano: FluidR3 GM (MIT)
- Script font: Pacifico (SIL Open Font License)
- Moon phases: formulas from Jean Meeus, *Astronomical Algorithms*
