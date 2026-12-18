# Louise's Flag Game

## Publish it on GitHub Pages (this is all you need)
1. Upload **`index.html`** to the root of your GitHub repository (replace the old one).
2. Repository **Settings → Pages →** deploy from the `main` branch, root folder.
3. Your game is live at `https://<your-username>.github.io/<repo-name>/`.

`index.html` is the whole game: HTML, CSS and JavaScript in one file. You can also just double-click it to play in a browser. It needs an internet connection (it loads the map data and fonts from public CDNs).

**Optional** (only for installing on an iPhone Home Screen and offline play): also upload `manifest.json`, `service-worker.js` and the `icons` folder to the same place. The game plays fine without them. If you use them, upload `service-worker.js` too whenever you update `index.html` (this version is `v9`), so phones pick up the new game.

`flag-game-upload.zip` contains exactly these files in the right layout. GitHub's web uploader does not unzip, so extract it first and upload the files.

## What the game does
- **Classic** and **Capital mode** (pick on the start screen), **2D map** or **3D globe** (button, top-left), a **stopwatch**, and separate leaderboards per mode (score, then faster time).
- **Capital mode:** name the flag, then its capital in 3 tries. Tap a city dot, type a name (dropdown suggestions), or browse the A-Z list. Picking a city asks **"Are you sure you want to lock in X?"** before it counts. Hints: after the **1st wrong capital** you get a **fact about the capital and its population**; after the **2nd** you get **where it is** (e.g. "in the north-east of the country"); the 3rd ends the game. Countries with several capitals (South Africa 3; Bolivia, Sri Lanka, Eswatini, Benin, Malaysia 2 each) need all of them, in any order, with 3 tries for each.
- After each country a popup shows the answers with a Flag | Capital toggle. In Capital mode it opens on the capital answers first.

## Changes in this version
**No dots on the map.** Tiny islands and territories that have no outline of their own (England, Scotland, Wales, Gibraltar, small islands...) no longer show a yellow dot, because a dot gives away where they are. They are still on the map, but you have to zoom in close to tap them: about 6x for most, 12x for England, Scotland, Wales and Gibraltar (the 3D globe needs half as much zoom). Zoom goes up to 3000x. They can always be picked by **search** or **Browse by continent**: search now ignores accents ("aland" finds Åland Islands, "curacao" finds Curaçao), understands alternate names (Falklands, St Helena, Macao, HK, Czech Republic, Ivory..., USA, Burma, Cape Verde...), and lists names that start with what you typed first. The continent list now refreshes when the territories switch is on (it gains Antarctica).

**No capital, no capital question.** Places that have no capital of their own are no longer asked for one. In **Capital mode** they are skipped entirely (the score is out of 193 instead of 197): Singapore, Monaco and Vatican City (city-states) and Nauru (no official capital; the government offices are in Yaren). With the territories switch on, Hong Kong, Macau, Gibraltar, Antarctica, Tokelau and the British Indian Ocean Territory are skipped too (229). In **Classic mode** their hints and answer popup say, for example, "Capital: none (it is a city-state)". They also no longer appear in the A-Z capital list.

**New: optional territories & dependencies.** A switch on the start screen (off by default, so the game is unchanged unless you tick it) adds 42 flags that are not countries: Hong Kong, Macau, Puerto Rico, Greenland, Gibraltar, Bermuda, Guam, the Faroe, Åland and Cook Islands, the Isle of Man, Jersey, Guernsey, French Polynesia, New Caledonia, Western Sahara, Antarctica and more, plus England, Scotland and Wales (with their own flag emoji). The score then runs out of 239 (229 in Capital mode, which skips the places with no capital). These have the same clues, facts, flag stories, capitals and city maps as the countries, and "Local dish" instead of "National dish" for most. England, Scotland and Wales have no outline of their own on the map. Games played with the switch on go on their own leaderboards (**Classic +** and **Capital +**), so they never mix with the standard boards. 14 territory flags were left out on purpose because their emoji is identical to another country's flag (Guadeloupe, Martinique, Réunion, Mayotte, French Guiana, Saint Martin, Saint Barthélemy, Wallis and Futuna and Saint Pierre and Miquelon show France's flag; Svalbard and Bouvet Island show Norway's; Caribbean Netherlands shows the Netherlands'; Heard Island shows Australia's; the US Minor Outlying Islands show the US flag), which would make a flag quiz unfair.

0. **Kosovo added** (🇽🇰) as the 197th country: flag, capital Pristina (also accepts Prishtina), facts, national dish, flag story, nearby cities for Capital mode, and it now counts as "next door" to Serbia, Albania, North Macedonia and Montenegro in the heat-map hints. The score now runs out of 197. **If you use the shared Firebase leaderboard, update its rules** with the ones below (they now allow scores up to 300 and the new board names `classic+` and `capital+`; older rules would reject extended-set scores).
1. **Country borders stay visible while you zoom and drag.** They are now one single line layer on top of the map (cheap to draw), kept about half a pixel wide at every zoom. While you are moving, a slightly lighter version of the line is drawn; the full detail returns when you stop.
2. **Flag and map fit on one screen.** The page is sized to the screen with Safari's toolbars showing, so the bottom bar no longer covers the map and there is no blank space under the page. The header and flag panel are tighter on phones, and the map fills whatever is left (about 290-470 px tall on typical phones, instead of being cut off). Desktop layout is unchanged.
   After a wrong guess the hint box appears above the map; on the smallest phones the lowest ~60-80 px of the map (southern ocean) then sits just below the screen edge, so scroll a little if you need it.

Earlier updates: capital hints swapped (fact + population first, location on the later attempt); much smoother 2D and 3D maps; city names always shown on the capital map; the dashed hint circle removed; small countries and islands zoomed in so every city dot sits inside the country (Maldives and Marshall Islands have no city dots: scattered atolls only a few pixels wide, so pick those by typing or from the list).

## Shared leaderboard (optional)
Leaderboards are saved per device by default. For one shared board, create a free Firebase Realtime Database, paste its four config values over the `YOUR_...` placeholders in `FIREBASE_CONFIG` near the top of the script in `index.html`, and use these rules:
```json
{ "rules": { "leaderboard": { ".read": true, ".indexOn": ["score"], "$entryId": {
  ".write": "!data.exists() && newData.hasChildren(['name','score','ts']) && newData.child('name').isString() && newData.child('name').val().length <= 20 && newData.child('score').isNumber() && newData.child('score').val() >= 0 && newData.child('score').val() <= 300 && (!newData.hasChild('time') || (newData.child('time').isNumber() && newData.child('time').val() >= 0)) && (!newData.hasChild('mode') || newData.child('mode').val().matches(/^(classic|capital)[+]?$/))" } } } }
```

## What was tested, and what wasn't
Tested in a real (Chromium) browser on the actual `index.html`: classic play, capital mode (lock-in, several capitals, hint order, game over), 2D and 3D maps, stopwatch/leaderboard, and the capital-map layout for all 197 countries.

**Speed:** measured with a stress-test map (about 120,000 outline points, similar to the real map) and the CPU slowed 4x to imitate a phone. Earlier version to now: 3D rotate 8 fps to about 38 fps; 2D zoom/pan 37-47 fps to about 45-52 fps, with borders now always visible (the test strokes every outline, about twice the real border length, so real speed should be a little better).

**Layout:** checked at 390x664 (Safari with bars), 390x760, 360x640, 390x844 and 430x932: the page exactly fills the screen, nothing scrolls, there is no blank gap, and the flag and the whole map are visible together. Opening a panel does not resize the map or reset your zoom.

**Territories switch:** tested in the same way (switch off = the game as before; switch on in Classic and Capital mode, the map, the A-Z list, the capital map of every extra that has city dots, and the separate leaderboards).

**Not tested:** a real iPhone/Safari, so real-phone speed and how every territory emoji looks are not checked (a few territory flags may look similar to another flag on some devices); and your real map outlines (no internet in my test environment). The facts, populations and cities for the territories were written from general knowledge, not looked up, so please tell me if you spot anything wrong. If it still feels slow on your phone, tell me which gesture (2D zoom, 2D drag, 3D) and I'll target that.
