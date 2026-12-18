# ellacabin

Site for https://ellacabin.logcabinscout.com/

One static page, `index.html`, with no build step and no outside libraries. It has a full-screen photo with a time-of-day slider (the windows light up at dusk), a before/after slider for the grounds, a two-photo gallery with a lightbox, and a short details strip.

Photos in `img/`:
- `front-1600.jpg`, `front-2268.jpg`: front view, landscaped (hero, "after", gallery)
- `front-tall-1200.jpg`: the same view uncropped, for phones
- `before-1600.jpg`: front view as photographed (the "before")
- `wide-1600.jpg`, `wide-2400.jpg`, `tall-1000.jpg`: the gable side, landscaped

If the front photo changes, the window glow positions (`.w1`–`.w4` in `index.html`) are percentages of the photo and may need moving.

Hosted on GitHub Pages from the `gh-pages` branch. The `CNAME` file sets the custom domain; DNS is a GoDaddy CNAME record `ellacabin` → `nolawi.github.io`.
