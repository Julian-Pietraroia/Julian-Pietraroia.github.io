# julian-pietraroia.github.io

Personal portfolio for hardware and manufacturing engineering.

**Live:** https://julian-pietraroia.github.io

## Stack

Plain HTML and one stylesheet. No JavaScript, no build step and no framework on
the portfolio pages. Push to `main` and GitHub Pages serves it. The only external
request is the Libre Caslon Text webfont.

```
index.html          home page
style.css           styles for the home page and project pages
high-stakes/  net-robot/  cup-pong-turret/
combat-robots/  line-follower/  tipping-point/  tower-takeover/
                    one index.html per project
assets/projects/    photos, videos and video stills
stomp-pad/  lamp-tinder/  linkage-sim/
                    standalone tools with their own code and styles
```

## Stomp Pad Studio

`stomp-pad/` (live at `/stomp-pad/`) turns a snowboard's own graphic, or an
uploaded design, into a 3D-printable stomp pad. The steps:

1. **Board:** upload a top-down photo, enter the length, and tap the nose,
   tail and both waist edges to measure the waist width. You can also type
   the width in.
2. **Design:** drag a box over the board photo, or upload a PNG, JPG or SVG.
3. **Customize:** colors are clustered automatically. Each color is set to
   Raised (grip), Flat (pad) or Cut (removed). The pad outline follows the
   design's silhouette. Size, border, thickness and detail all update live in
   3D and as an overlay on the board photo.
4. **Download:** one STL, or one STL per color for multi-material printers.

Like the rest of the site it has no dependencies. `core.js` holds the geometry:
k-means colors, distance-transform morphology, marching-squares contours, ear
clipping, extrusion and binary STL. `index.html` holds the UI and a small
WebGL viewer. Everything runs client-side.

## Updating

- **Home page robots:** each one is a `project-row` block in `index.html`. Copy
  one to add a robot. `flip` puts the photo on the right and `tall` is for
  portrait photos.
- **Project page photos:** put the file in `assets/projects/` and copy a
  `<figure>` block. `--at` is a range of columns on a 12 column grid
  (`--at: 1 / 9` is the left two thirds). Phones ignore it and stack.
- **Add a project:** copy a project folder, edit it, and add a row for it to
  `index.html`. Change the title, description, canonical and `og:` tags too.
- **Videos** need a still named `<video>-still.jpg` for the poster.
- **Link previews** use `assets/social.jpg`, 1200 by 630, on the home page.
- The visible copy avoids colons and semicolons.

## Local preview

```bash
python3 -m http.server 8000 --directory .
```

Then open http://localhost:8000.
