# Neuro-Box - phone app

Full-screen layout made for tall phones (Pixel 9 Pro). The original round version is still here as `circle.html`.

The Neuro-Box design as an app for your phone: full screen, works offline after the first open, sound and tilt included.

A phone only offers "Install app" for a page served over https, so these files need a home on the web once.
The free, permanent way (and it's where the project is going anyway) is GitHub Pages:

1. On github.com, create a new public repository, e.g. `breathe`.
2. **Add file -> Upload files**, drag in everything in this folder (index.html, manifest.webmanifest, sw.js,
   the three icon-*.png files and BebasNeue-Regular.ttf), and press **Commit changes**.
3. **Settings -> Pages**: under *Branch* choose `main` and `/ (root)`, press **Save**.
   After a minute the page shows your link, like `https://YOURNAME.github.io/breathe/`.
4. On your Android phone, open that link in **Chrome**, tap the **three dots -> Install app**
   (or *Add to Home screen*). Neuro-Box appears on your home screen with its own icon and opens full screen.

Updating later: upload the new index.html over the old one; the app picks it up the next time it opens online.


## Versions
- `index.html` — the current, simpler phone version (backgrounds, settings hub, quiet home icons).
- `classic.html` — the previous full-screen design, kept for the Waveshare.
- `circle.html` — the original round design.


## Install
- **Android (Chrome):** open the link, tap the menu (three dots), then **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

The layout adapts to any phone: notches, Dynamic Island, punch-hole cameras and the iPhone home bar are kept clear, and on tablets or unfolded foldables it shows as a centered phone-shaped column.
