# Pufferfish

Something I was messing around with on a weekend. It's a toy, not a product.

Drop in any image and it puffs up into a **real 3D solid** — actual generated geometry with real
surface normals, lit and spinning on a **transparent canvas**, so it composites onto whatever
background is already there.

Put in a photo of a ball and you get a ball: a genuine sphere that rolls. Put in a logo and you get
that logo inflated into a solid you can turn edge-on. It is not a picture on a spinning card.

One self-contained `index.html`. No build step, no dependencies, no CDN, no server. Everything runs
in the browser on your device — nothing is uploaded anywhere.

## How it turns a flat image into a solid

Per image, in about a tenth of a second:

1. **Matte** — uses the alpha channel if the image has one. If it doesn't (a JPEG of a product on
   a white table), the background is flood-keyed from the border, following smooth gradients.
2. **Distance transform** — exact euclidean distance from every interior pixel to the outline.
   The frame counts as outside, so a subject cropped by the edge of the image is closed off there.
3. **Inflation** — height is the upper envelope of every sphere that fits inside the silhouette:

   ```
   h(p) = max over c of  sqrt( dist(c)² − |c−p|² )
   ```

   Squared, that's a max-plus dilation by a paraboloid — the exact dual of the distance transform,
   so it's the same O(n) routine run on `−dist²`. A circular silhouette inflates into a
   **mathematically exact sphere**; a letter stroke of half-width *w* inflates into an exact
   half-cylinder of radius *w*, so thin type stays a low ridge instead of a noodle.
   There is no shape classification anywhere — the geometry falls out of the silhouette.
4. **Mesh** — front and back skins over the silhouette. Height falls to zero at the outline, so
   the two skins meet there on their own: no rim strip, no seam.
5. **Light** — real per-vertex normals, depth-tested, alpha preserved end to end.

Height is stored normalised, so the **Depth** slider reshapes the solid *and* its normals live,
without rebuilding the mesh.

## Shape modes

| Mode | What you get |
|---|---|
| **Auto** | Picks for you: a round subject becomes a sphere, anything else inflates, an image with no clear subject becomes a panel |
| **Inflate** | Silhouette inflation, as above. The right answer for logos and cut-out objects |
| **Sphere** | A fitted sphere with the image applied as an orthographic sphere map — head-on it reproduces the photo exactly, the far side is its mirror, and the two agree exactly on the silhouette, so there's no seam and no pole pinch |
| **Panel** | A rounded card with relief. For landscapes, screenshots, anything full-bleed |

## Controls

| Control | What it does |
|---|---|
| Spin speed | Rotation rate (0 = still) |
| Depth | How far it inflates. **1.00 is physically true** — a ball photo becomes a real sphere |
| Relief detail | Adds surface displacement from image luminance. Makes embossed logo detail pop; leave low for clean objects |
| Cutout tolerance | How aggressively the background is keyed. Raise it for a busy or gradient background |
| Aura intensity | Strength of the glow behind the object |
| Gloss / sheen | Strength of the specular highlight |
| Aura hue | Shifts the holographic colour of the glow |
| Tilt | Vertical tilt |

**Material** switches between *Aura* (the neon identity — hue-cycling glow, gloss sweep, fresnel rim,
now driven by real normals) and *Studio* (key light, warm kicker, plausible specular — reads like a
real lit object).

**Drag the object to orbit it.** That's the fastest way to see it really is a solid.

## Any image

Alpha PNGs, JPEGs with a background, EXIF-rotated phone photos, animated GIFs (first frame), and very
large uploads (progressively halved before analysis so they don't alias) all work. Images with no
clear subject fall back to a panel rather than getting mangled into a blob.

Background keying on a busy photo is a heuristic and will sometimes cut badly — that's what the
**Cutout tolerance** slider and the manual **Shape** modes are for.

## Export (transparent)

- **PNG frame** — saves the current frame as a transparent PNG. Works everywhere.
- **WebM loop** — records one full rotation as a transparent-background WebM. Alpha in WebM is
  preserved in Chromium-based browsers (Chrome, Edge, Arc, Brave); other browsers save a
  solid-background clip, so use PNG there.

## Drop it into your own site

```html
<iframe src="index.html" style="width:520px;height:520px;border:0;background:transparent" allowtransparency="true"></iframe>
```

Or take the exported transparent PNG / WebM and place it directly.

## Run it

Open `index.html` in a browser. That's the whole thing.

## Why it exists

No reason. I wanted to see whether a single flat image could be turned into honest 3D geometry
without a mesh library, a depth model, or a build step — and how far the distance transform could
be pushed to do it. It can, and fairly far. That's the entire point of the repo.
