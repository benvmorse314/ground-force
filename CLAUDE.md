# Ground Force - project brain

Personal 12-week golf power training tracker for Ben. NOT a MikeTeeVee client job -
do not register it in the vault's 30 Projects/Projects.md (personal projects stay off
the client rails; see the MTV_Reverie teardown incident).

## Facts

- **Live site:** https://benvmorse314.github.io/ground-force/ (GitHub Pages, main branch, root folder)
- **Repo:** https://github.com/benvmorse314/ground-force (account: benvmorse314)
- **Vault notes:** `E:\The Lab\40 Areas\44 Health & Fitness\Ground Force\` (hub + Deployment)
- **KPI:** driver clubhead speed, wk 0 vs wk 12 test days
- **Sibling app:** Yardage Book (`E:\yardage-book`, same Pages account) - the
  two apps share the benvmorse314.github.io origin and read each other's
  localStorage READ-ONLY: Yardage Book reads `gf-data-v1` (driver CHS tests),
  Ground Force's Progress view reads `yb-data-v1` (`ybLinkCard()`). Neither
  app may EVER write the other's key.

## Architecture

Single self-contained `index.html` (vanilla HTML/CSS/JS, no build step, no external
dependencies) + PWA sidecars (`manifest.webmanifest`, `sw.js`, `icons/`, `fonts/`).
Fonts are self-hosted OFL woff2 subsets (Big Shoulders Display, Archivo, IBM Plex Mono)
so offline works and no CDN is hit at runtime.

- Rendering: innerHTML string templates per tab; event delegation via `data-act` attributes
  on `document.body` (handleTap / handleInput).
- Views: TRAIN (set logging), PROGRAM (reference), PROGRESS (charts/tests/history), TUNE (settings).
- Program data: `PROGRAM` / `SCHEME` / `BLOCKS` consts at top of the script.
- State: single object `S`, persisted to localStorage key **`gf-data-v1`**
  (logs keyed `date_dayId`, entries per exercise `[{w,r,c}]`; plus settings/swaps/targets/tests/desk).

## Hard rules

1. **Never break stored data.** `gf-data-v1` must survive every change - add fields with
   defensive defaults on load (see the existing `if(!S.tests)` pattern); never rename the
   key or wipe. Real training logs live only in that key on Ben's phone.
2. **ASCII-only source.** Non-ASCII glyphs go in as `\uXXXX` escapes (JS strings) or HTML
   entities - the existing code does this everywhere. Ben's toolchain garbles raw
   non-ASCII through cp1252.
3. **Stay single-file + sidecars.** No frameworks, no build step, no CDN dependencies.
   The app must work offline once cached.
4. After editing `sw.js`-cached assets, bump the cache version constant in `sw.js` or
   installed clients keep serving the old build.

## Deploy loop (PowerShell)

```
git add -A; git commit -m "..."; git push
# Pages rebuilds automatically (~30s). Verify:
(Invoke-WebRequest -Uri "https://benvmorse314.github.io/ground-force/" -Method Head -UseBasicParsing).StatusCode   # expect 200
```

CDN may serve a cached page for up to ~10 min after a push.

## Local preview

`.claude/launch.json` defines the `ground-force` server (`python -m http.server 8123`).
Use the preview tools against http://localhost:8123/. Service workers work on localhost http.
