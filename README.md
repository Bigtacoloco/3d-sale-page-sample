# 3D sale page sample

Live: https://bigtacoloco.github.io/3d-sale-page-sample/

**Everything here is made up.** The trailer, smoker, car hauler and storage building are invented products,
drawn in code. Nothing is for sale. The prices are sample prices. The pages make no sales or results claims.

## Pages

- `index.html`: 12 ft dump trailer. You can spin, zoom, tap a part, take it apart and raise the bed. It also has
  4 finish chips (Cardinal red, Black, Forest green, Galvanized) and a 6 ft size figure you can turn off.
  Textures are drawn on a canvas when the page loads. There are no image, HDR or model files.
- `smoker/`, `hauler/`, `shed/`: three more made-up samples.
- `deck/`: a made-up small home with a backyard deck, paver patio and fire pit. It has 4 deck-stain chips,
  an evening-lights view, take-it-apart, a 6 ft size figure and tap-a-part labels. All textures (wood, siding,
  shingles, pavers, stone, grass, mulch) are drawn on a canvas at load. It supports embed mode the same way.

## Embed mode

When `index.html` loads inside an iframe, or with `?embed=1`, it shows only the 3D stage, the
"sample model" badge and the controls, filling the frame.

## three.js

three.js r0.170.0 is bundled in `vendor/three/` (MIT, see `vendor/three/LICENSE`). Nothing loads from a CDN.

## Open it locally

The ES modules do not load from `file://`, so run a small local server:

```bash
python -m http.server 8765 --bind 127.0.0.1
# then open http://127.0.0.1:8765/  (or /?embed=1)
```
