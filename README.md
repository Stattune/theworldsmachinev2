# Clap Sebastian’s Cheeks Clicker

A Cookie Clicker–style clicker. Clap the face, buy helpers and upgrades, earn stars.

## What changed in this version
- Three faces: neutral, clapped (`sebastian-clapped.webp`), and clapped too hard (`sebastian-hard.webp`). The hard face shows after fast clicking or during a frenzy.
- Three-column layout on wide screens: face, crowd, store. It stacks on phones.
- Upgrades are icon tiles. Tap one to read it, tap again to buy.
- Each helper doubles its output at 10, 25, 50, 100 and 150 owned.
- New helpers: Clap factory, Clap portal, Time machine. New upgrades: Cheek armor, Rhythm engine.
- 👏 rain in the background that grows with your claps per second (off on Low quality).
- More achievements and news headlines, and number names up to Sx.

## Save files
Menu > Save to file downloads `save.clap` (a JSON text file) and also keeps a copy in the browser. Menu > Load file opens one. Autosave still runs every few seconds.

## Also new
- Golden stars have three effects: Frenzy (7x), Lucky (about a minute of claps) and Click frenzy (clicks 20x).
- Research: stars are kept when you start over and are spent in the store on research that can be bought again and again with no limit (Stronger palms, Faster helpers, Star magnet, Head start, Bargain hunter). Each level costs more stars than the last.
- Stats in the Menu: clicks, cheek hits, best combo, time played.

- Achievements and stats are always visible in the middle column. The Menu and Sound buttons moved under the big clap button, with a Theme button (auto, dark, light).

- Menu settings: volume, vibration, falling 👏, news ticker, short or full numbers, fullscreen, reset settings, plus a how-to-play section.
- Quality levels now differ clearly: Low turns off sparks, rings, squish and falling claps; Ultra adds a bigger squish, screen shake and denser falling claps.
- Photos re-exported at full crop size for a sharper face.

- Menu > Enter code: `100KCLAPS` (+100,000 claps), `1MCLAPS` (+1,000,000 claps), `2XBOOST` (2x claps for 5 minutes). Each code works once per save. To add more, add a line to the `CODES` table in `index.html`.

## Startup screen
On load you get an animated splash with Sebastian’s face, floating 👏, and two buttons:
- **PLAY** — fades the splash out and starts the game (plays the anime clap sound once)
- **Settings** — opens the same Menu so you can change volume, voice lines, quality, etc. before playing

## Voice lines
Menu > Settings has a **Voice lines** toggle.
- **Off (Normal)**: only the anime ahh clap sound plays.
- **On (VoiceOver)**: when Sebastian says a line (Ow / Hey / Ouch / Not so hard / My cheeks) the matching voice clip also plays. The anime clap sound still plays on every clap.

Voice files: `ow.mp3`, `hey.mp3`, `ouch.mp3`, `not-so-hard.mp3`, `my-cheeks.mp3`.

## Deploy to Vercel
Keep `index.html`, `anime-ahh.mp3`, the five voice `.mp3` files and the three `sebastian-*.webp` files in the same folder. Set the Root Directory to `clap-sebastians-cheeks-clicker` if nested. No build command is needed.
