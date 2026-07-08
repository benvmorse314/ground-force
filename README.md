# Ground Force

Personal project - NOT a client/MikeTeeVee job.

A 12-week primal golf power program tracker. Single-file, self-contained web app
(vanilla HTML/CSS/JS, no build step, no dependencies) plus a thin PWA layer so it
installs to a phone home screen and works offline in the gym.

- **Live:** https://benvmorse314.github.io/ground-force/
- **Repo:** https://github.com/benvmorse314/ground-force
- **Working folder:** E:\ground-force

## The program

Three 4-week blocks (Foundation -> Force -> Speed), four training days per week
(Lower Power + Squat / Upper Strength + Hang / Primal Power / Hinge + Build),
week-0 vs week-12 test days. KPI: driver clubhead speed.

## Dev

No build. Serve the folder with any static server and open index.html:

```
python -m http.server 8123
```

Deploy = push to `main`; GitHub Pages rebuilds automatically (serving from main / root).
All user data lives in localStorage (`gf-data-v1`) - schema changes must migrate
forward, never wipe.
