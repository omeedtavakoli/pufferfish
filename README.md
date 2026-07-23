# AURA 3D · Logo Studio

Drop in any logo or image and it becomes a slowly-spinning, glossy, aura-lit 3D object on a **transparent canvas** — so you can drop it onto a site and it sits over whatever background is already there.

It's one self-contained `index.html`. No build step, no dependencies, no server. Everything runs in the browser on your device — nothing is uploaded anywhere.

## What it does

- **Any image → 3D.** Upload, drag-and-drop, or paste an image. Transparent PNGs look best (the transparency is preserved), but any picture works.
- **Real WebGL 3D.** Hand-written renderer with a perspective camera and a rotating textured slab — no Three.js, no CDN.
- **Aura.** A blurred, hue-cycling, pulsing glow behind the logo. Tune intensity and hue.
- **Gloss.** An animated laminate highlight sweeps across the surface, plus a fresnel rim that lights up as the object turns edge-on.
- **Transparent everywhere.** The canvas clears to full transparency, so the result composites onto any website background. The "Preview background" switcher (Alpha / Dark / Light / Brand) just proves it — it isn't part of the export.
- **Slow, controllable spin** with a gentle float, plus tilt and thickness controls.

## Controls

| Control | What it does |
|---|---|
| Spin speed | Rotation rate (0 = still) |
| Aura intensity | Strength of the glow behind the logo |
| Gloss / sheen | Strength of the moving highlight on top |
| Aura hue | Shifts the holographic color of the glow |
| Thickness | Depth of the slab (visible as it turns edge-on) |
| Tilt | Vertical tilt of the object |

## Export (transparent)

- **PNG frame** — saves the current frame as a transparent PNG. Works everywhere.
- **WebM loop** — records one full rotation as a transparent-background WebM. Alpha in WebM is preserved in Chromium-based browsers (Chrome, Edge, Arc, Brave); other browsers save a solid-background clip, so use PNG there.

## Drop it into your own site

The whole thing is one file. Easiest embed:

```html
<iframe src="index.html" style="width:520px;height:520px;border:0;background:transparent" allowtransparency="true"></iframe>
```

Or take the exported transparent PNG / WebM and place it directly.

## Run it

Just open `index.html` in a browser. That's the whole thing.
