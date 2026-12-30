# Hay log

An offline web app for logging hay nets. Enter the weight of a filled net for each horse; the app takes off the empty net weight, saves the hay, and shows totals per horse by day, week, month and year.

## Install on an iPhone

1. Serve this folder over HTTPS, for example with GitHub Pages.
2. Open the address in Safari, tap Share, then Add to Home Screen.
3. Open it once from the new icon while online. It then works offline.

The log is stored only on that phone. Use Settings > Save backup to keep a copy.

## Changing the app

There is no build step. Edit `index.html`, then change `VERSION` in `sw.js` so installed phones pick up the new copy.
