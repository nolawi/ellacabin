# ellacabin

Site for https://ellacabin.logcabinscout.com/

One static page, `index.html`, with no build step and no outside libraries. It has a full-screen photo with a time-of-day slider (the windows light up at dusk) and scroll/pointer parallax on the title and photo, then a gallery with a lightbox where the drawing of the gable side switches between light and dark.

Photos in `img/`:
- `summer-1392.jpg`, `summer-2000.jpg`: front view, AI-edited to summer with finished landscaping (hero and gallery)
- `gable-pencil-*.jpg`: the gable side as a pencil drawing on a white drafting sheet (gallery, Light)
- `gable-ink-*.jpg`: the same as a white-ink drawing on dark (gallery, Dark); both are made from `wide-2400.jpg`
- `gable-sketch-*.jpg`: earlier pencil version, not used
- `wide-1600.jpg`, `wide-2400.jpg`: the gable side photo, landscaped
- `original-front.jpg`: the front photo as taken, kept as the source for edits
- `front-*.jpg`, `before-1600.jpg`, `tall-1000.jpg`: earlier versions, no longer used on the page

If the hero photo changes, the window glow positions (`.w1`–`.w4` in `index.html`) are percentages of the photo and need moving.

Hosted on GitHub Pages from the `gh-pages` branch. The `CNAME` file sets the custom domain; DNS is a GoDaddy CNAME record `ellacabin` → `nolawi.github.io`.
