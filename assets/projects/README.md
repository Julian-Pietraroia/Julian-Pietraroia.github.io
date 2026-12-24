# Project media

Photos and videos used by the project pages. `*-still.jpg` files are video posters.

`vex-worlds-trophies.jpg` is a photo by @Iain05 and is not used on the site.
The RC car drawings are only the ones whose title block reads JULIAN PIETRAROIA.
The source reports also contain teammates' drawings.

**Do not publish the source PDFs.** Their title pages carry six students' full
names and student numbers.

## Converting

No ffmpeg needed. macOS ships `avconvert`, which handles HEVC to H.264:

```bash
avconvert --source IMG_1234.MOV --output line-follower.mp4 --preset PresetMediumQuality --replace
```

`PresetMediumQuality` is the sweet spot: it took a 31 MB HEVC clip down to
1.3 MB. `Preset1280x720` and `Preset960x540` keep more detail but ran 5 to 17 MB
for the same 12 seconds. Check the result plays in Chrome, not just QuickTime.

Stills come off an iPhone as HEIC, which Safari renders but other browsers do
not. Convert and resize in one step:

```bash
sips -s format jpeg -s formatOptions 82 -Z 1400 IMG_1234.HEIC --out photo.jpg
```

If you do have ffmpeg, it gives finer control over the size/quality trade:

```bash
ffmpeg -i input.mov -an -vf "scale='min(1280,iw)':-2" -c:v libx264 -crf 26 -preset slow -movflags +faststart out.mp4
```

## Adding a card or a slide

Cards live in `index.html` in the `<section id="work">` block. Every piece of
media is a `.slide` carrying `data-src`, and a card with two or more slides
becomes a slideshow automatically, dots and all.

```html
<video class="slide work__video" data-src="assets/projects/clip.mp4"
       muted playsinline preload="none"></video>
<img class="slide work__img" data-src="assets/projects/photo.jpg" alt="...">
```

Add `loop` to a video only when it is the card's single slide. In a slideshow
the video must end for the deck to advance, so a looping video would stall it.

Set `--ratio` on `.work__frame` to suit the media, and note that every slide in
a card shares that one frame, so mixed orientations get cropped to fit. Then
edit the title, blurb, and tag. Nothing else needs wiring up.
