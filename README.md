# Cupcakery

A calm, touch-friendly cupcake decorating app for phones and tablets.

- **Cupcake:** pick the paper color and pattern, and the cake flavor.
- **Frosting:** pick a color (or rainbow) and a style: swirl, dome, rose or drip.
- **Toppings:** pick sprinkles, pearls, a cherry, a berry, hearts, stars, gumdrops, flowers or candles. Tap the cupcake to add one, and drag to move it. Some toppings use the chosen candy color.
- **Undo** reverses the last change. **New** starts a fresh cupcake, and Undo can bring the old one back.
- **⭐ Save** puts the cupcake on the shelf. Tap a cupcake on the shelf to decorate it again.

There are no sounds, timers or scores. Everything is saved on the device and nothing is sent anywhere. It works offline and can be added to the home screen.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / (root)**. The site is served at `https://<username>.github.io/cupcakery/`.

## Files

- `js/cupcake.js`: drawing for liners, cake, frosting styles and toppings (in unit coordinates)
- `js/app.js`: the decorating screen, undo, the shelf and saving
- `css/style.css`: layout (panel below in portrait, beside in landscape)
- `sw.js`, `manifest.webmanifest`, `icons/`: offline support and home-screen app
