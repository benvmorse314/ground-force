# Ground Force - project brain

Personal 12-week golf power training tracker for Ben. NOT a MikeTeeVee client job -
do not register it in the vault's 30 Projects/Projects.md (personal projects stay off
the client rails; see the MTV_Reverie teardown incident).

## Facts

- **Live site:** https://benvmorse314.github.io/ground-force/ (GitHub Pages, main branch, root folder)
- **Repo:** https://github.com/benvmorse314/ground-force (account: benvmorse314)
- **Vault notes:** `E:\The Lab\40 Areas\44 Health & Fitness\Ground Force\` (hub + Deployment)
- **Working folder:** G:\ground-force (moved off E: in October 2026)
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
  (logs keyed `date_dayId`, entries per exercise `[{w,r,c}]`; plus settings/swaps/targets/tests/desk/hips).
- **Hip Reset (v2.1):** a daily evening mobility block for early extension on TRAIN, below the
  Anti-Desk card. `HIPS` (7 check-offs), `HIPS_PRE` (pre-swing list incl. the butt-to-chair
  drill) and `HIPS_CHECK` (Sunday self-test) are consts; check-offs live in `S.hips[date]`
  as a bool array. Ben is LEFT-handed: lead = RIGHT hip, and the copy says so.

## Hard rules

1. **Never break stored data.** `gf-data-v1` must survive every change - add fields with
   defensive defaults on load (see the existing `if(!S.tests)` pattern); never rename the
   key or wipe. Real training logs live only in that key on Ben's phone.
2. **ASCII-only source.** Non-ASCII glyphs go in as `\uXXXX` escapes (JS strings) or HTML
   entities - the existing code does this everywhere. Ben's toolchain garbles raw
   non-ASCII through cp1252.
3. **Stay single-file + sidecars.** No frameworks, no build step, no CDN dependencies.
   The app must work offline once cached.
4. **Every deploy bumps TWO numbers together:** `VER` in `sw.js` (`gf-vX.Y.Z`) and `APP_VER`
   in `index.html` (`X.Y.Z`). `APP_VER` shows in the TUNE footer and TUNE > APP - the only way
   to tell from the phone which build is running. A byte-changed `sw.js` is also what
   TRIGGERS the update on an installed phone, so a deploy without the bump never reaches it.
5. **How a new build reaches an installed iPhone (v2.1 - do not weaken):** install fetches the
   shell with `cache: 'reload'` (GitHub Pages serves `max-age=600`); navigations use
   `fetch(url, {cache: 'no-store'})` and fall back to the cached shell only offline; on
   `activate`, when an older `gf-` cache existed, the worker calls `client.navigate()` on every
   open window (a home-screen app has no reload button; `pagehide` flushes the save first);
   the page calls `registration.update()` on every return to the foreground (iOS resumes a
   home-screen app without navigating); TUNE > APP > Check for update is the manual escape
   hatch; `boot()` restores tab / date / day once from sessionStorage `gf-ui` after that reload.
6. **Cache Storage is per ORIGIN and this origin is shared with Yardage Book.** The worker only
   deletes caches starting `gf-`. (Through v2.0.2 it deleted every cache that was not its
   own, wiping Yardage Book's offline shell on each Ground Force deploy.)
7. **Testing the worker:** the built-in Browser pane cannot register a service worker. Use
   Claude in Chrome, or headless Chrome with a throwaway `--user-data-dir` driven over the
   DevTools protocol. Upgrade test: `git stash push -- index.html sw.js` (serve the live build),
   load it twice, `git stash pop`, call `registration.update()` from the OLD page, and confirm
   it reloads itself into the new build. Stash only those two files - never a README or other
   work that is not yours.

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
