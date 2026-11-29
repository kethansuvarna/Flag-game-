# Louise's Flag Game

## Publish it on GitHub Pages (this is all you need)
1. Upload **`index.html`** to the root of your GitHub repository (replace the old one).
2. Repository **Settings → Pages →** deploy from the `main` branch, root folder.
3. Your game is live at `https://<your-username>.github.io/<repo-name>/`.

`index.html` is the whole game: HTML, CSS and JavaScript in one file. You can also just double-click it to play in a browser. It needs an internet connection (it loads the map data and fonts from public CDNs).

**Optional** (only for installing on an iPhone Home Screen and offline play): also upload `manifest.json`, `service-worker.js` and the `icons` folder to the same place. The game plays fine without them.

## What the game does
- **Classic** and **Capital mode** (pick on the start screen), **2D map** or **3D globe** (button, top-left), a **stopwatch**, and separate leaderboards per mode (score, then faster time).
- **Capital mode:** name the flag, then its capital in 3 tries. Tap a city dot, type a name (dropdown suggestions), or browse the A-Z list. Picking a city asks **"Are you sure you want to lock in X?"** before it counts. Countries with several capitals (South Africa 3; Bolivia, Sri Lanka, Eswatini, Benin, Malaysia 2 each) need all of them, in any order, with 3 tries for each.
- After each country a popup shows the answers with a Flag | Capital toggle. In Capital mode it opens on the capital answers first.

## Changes in this version
1. **City names are always shown** on the capital map (placed so they don't overlap), not only after tapping.
2. **The dashed hint circle is removed.** After a wrong capital you still get the written location hint ("The capital is in the north-east of the country").
3. **Small countries and islands are zoomed in tightly** so every city dot sits inside the country. City lists for island nations only use cities on the capital's own island. Maldives and Marshall Islands (scattered atolls only a few pixels wide) have no city dots: pick those by typing or from the list.
4. This README and the files.

## Updating later
Change files, upload to GitHub, and (only if you use the optional app files) edit `CACHE_VERSION` in `service-worker.js` (now `v5`, next `v6`) so phones pick up the new version.

## Shared leaderboard (optional)
Leaderboards are saved per device by default. For one shared board, create a free Firebase Realtime Database, paste its four config values over the `YOUR_...` placeholders in `FIREBASE_CONFIG` near the top of the script in `index.html`, and use these rules:
```json
{ "rules": { "leaderboard": { ".read": true, ".indexOn": ["score"], "$entryId": {
  ".write": "!data.exists() && newData.hasChildren(['name','score','ts']) && newData.child('name').isString() && newData.child('name').val().length <= 20 && newData.child('score').isNumber() && newData.child('score').val() >= 0 && newData.child('score').val() <= 196 && (!newData.hasChild('time') || (newData.child('time').isNumber() && newData.child('time').val() >= 0)) && (!newData.hasChild('mode') || newData.child('mode').val() === 'classic' || newData.child('mode').val() === 'capital')" } } } }
```

## What was tested, and what wasn't
Tested in a real (Chromium) browser on the actual `index.html`: classic play, capital mode, names shown immediately, the lock-in popup, no dashed circle, capital-first popup, and the layout of the capital map for all 196 countries (dots inside the map, at least 18px apart, names not overlapping). For San Marino, São Tomé, Andorra, Liechtenstein, Malta, Seychelles, Cabo Verde, Comoros, Micronesia, Tonga, Antigua, Sri Lanka, Palau and Barbados every dot was inside the country's outline.

**Not tested:** a real iPhone/Safari; and your real map outlines. My test environment had no internet, so tiny countries were stood in for by simplified shapes with their true bounding boxes. Please look at San Marino, São Tomé and Príncipe, Malta, Seychelles and Monaco on your phone and tell me if any dot still looks off. The city and population data were written from general knowledge, not looked up.
