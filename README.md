# Yu-Gi-Oh! Timer (iPhone home-screen web app)

A two-player duel clock for casual Yu-Gi-Oh! play: red vs blue player clocks (Master Duel-style time banking),
a 50-minute match clock, and Judge Pause with a count-up judge timer that is added back to the match time.

This is the same page as the claude.ai artifact and the Android app, packaged as an installable web app
(manifest, icons and an offline service worker) so it can live on an iPhone home screen.

## Install on iPhone
1. Open the GitHub Pages link in **Safari** (not Chrome).
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open it once while online; after that it works offline.

## Limits on iPhone
- Web pages can't vibrate on iPhone, so the vibration alerts are skipped (sounds and colour changes still work).
- The click sounds may be silent while the phone's silent switch is on.

## Updating
Edit `index.html`, then bump `VERSION` in `sw.js` so installed copies fetch the new version.

Fan-made tool, not affiliated with or endorsed by Konami.
