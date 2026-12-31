# सोनं घ्या (Sona Ghya)

A New Year greeting based on the Marathi custom of giving apta leaves as gold. Pluck a leaf, write a wish, rub it until it turns gold, and send it as a link.

## Put it online with GitHub Pages

1. Create a public repository and upload `index.html`, `sona-loop.mp3` and this README to its top level.
2. Go to Settings > Pages. Under "Deploy from a branch", choose `main` and `/ (root)`, then Save.
3. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

Links made on the live site use that address automatically.

## Good to know

- Test sending from the live site, not by opening the file on your computer. Opened as a file, the page has no web address of its own to put in the link.
- Each wish is stored inside its link, not on a server. Anyone with the link can read it.
- Browsers block sound until the first tap, so the music starts then. The taal button in the corner turns all sound off.
- Fonts (Yatra One, Kalam, Mukta) load from Google Fonts. Everything else is in these files.

## Music

`sona-loop.mp3` is an original 38-second loop made for this page with synthesised dholki, tuntuna, harmonium, bansuri and taal. To use your own track, replace the file and set `LEN` (loop length in seconds) and `PAD` (seconds to skip at the start) near `const LOOP` in `index.html`.
