# RF Hunter

A browser arcade game: a 2D antenna fires RF lightning bolts at passing airplanes over pixel-art landscapes and world landmarks.

![RF Hunter](RF-Hunter.png)

## Play

Open `RF-Hunter.html` in any modern browser. It is a single self-contained file with no dependencies.

## Project layout

```
RF-Hunter.html        bundled, playable game (generated)
rf-hunter/
  bundle.sh           checks the JS and inlines it into ../RF-Hunter.html
  dist/
    index.html        page shell, styles and HUD
    game.js           core loop, input, scoring
    art.js            sprites and drawing helpers
    atlas.js          newer locations, sky palettes and scenery
    detail.js         extra background and foreground detail for the newer locations
    ambient.js        ambient effects
    wildlife.js       birds and other critters
    events.js         in-game events
*.png                 screenshots
```

## Development

Edit files in `rf-hunter/dist/`, then rebuild the single-file version (requires Node.js):

```sh
cd rf-hunter
bash bundle.sh
```

To play the unbundled version, serve the folder and open `index.html`:

```sh
cd rf-hunter/dist && python3 -m http.server 8000
```
