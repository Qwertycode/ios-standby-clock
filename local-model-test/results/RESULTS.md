# Inkling 2 Mini (UD-Q2_K_XL) vs. the reference app

## Run

| | |
|---|---|
| Hardware | MacBook Air M5, 16 GB, LM Studio |
| Output | `index.html` 1,777 lines / 75 KB, `Dockerfile`, `docker-compose.yml` |
| Tokens | 2,185 prompt + 25,539 generated (thinking + answer) |
| Speed | **2.38 tokens/s**, 49 s to first token |
| Time | **10,770 s (about 3 h)** |
| Finished | By itself (`eosFound`), no Continue needed |

2.4 tokens/s is several times slower than this quant should run on an M-series Mac, so the Mac was most likely short on memory and swapping.

## Test method

- All apps were served by nginx in Docker and tested in Chromium (Playwright).
- Every app got the same frozen time (Thu 3 Dec 2026 10:10:30, Berlin), the same fake Open-Meteo response and the same key presses.
- Three versions:
  - **ref**: this repo's `index.html`.
  - **cand**: the model's output, exactly as written.
  - **patched**: the model's output with only its two fatal lines removed (lines 973 and 1222), to see what the rest of the code does.

## Result

**As written, the app doesn't run: you get a fully black screen.**

1. **Syntax error, line 1222:** `clone.querySelectorAll("line")[/* find hands by order */];`. The browser can't parse the script, so no JavaScript runs at all.
   - The `#dimOverlay` (black, opacity 1 until JS sets it) then covers everything, so not even the static HTML shows.
2. **Strict-mode error, line 973:** `t = null;` assigns to a variable that was never declared. With #1 fixed, this throws in `buildDial()` and stops the script again.

After removing those two lines (the `patched` version):

3. **All three faces sit on top of each other.** Every `.face` is `position: absolute; inset: 0` inside the sliding `.faces` row.
   - Face 1 shows the dial, the split cards and the big digital time overlapping.
   - Faces 2 and 3 are empty, because the whole stack slides off screen.
4. **Night mode never turns on by itself.** `updateNightMode()` only runs at load and when a setting changes; there's no timer. In the test, the patched copy stayed white after 22:30, while the reference turned red.
5. **Weather overwrites the calendar.** `fetchWeather()` writes into the widget slot whatever widget is selected: every 15 minutes, and on a °C/°F change.
6. **Cached weather is always labelled "stale".** Any re-render goes through `renderWeatherFromCache()`, which passes `stale = true`.
7. **Calendar ‹ › doesn't update the title.** It changes the days, but the month name stays the same.
8. **Double-tap swaps twice on desktop, so nothing changes.** Both a `dblclick` handler and a custom two-tap detector call `cycleSide()`.
9. **The split face rebuilds its clock every second.** The DOM is rebuilt each second, so the split dial's second hand jumps instead of sweeping.
10. **Forced orientation doesn't rotate touch input.** `stagePoint()` is written but never used, so swipes go the wrong way when the stage is rotated.
11. **Leftover and placeholder code**, although the prompt said "no placeholders":
    - `waitCheck()` and `html = html; // placeholder guard`
    - `if (S.smooth || true)`
    - `digitalText()` returns the same string on both branches
    - unused `rotationFace2`, `frame`, `frameTickOnly`, `fmtDigital`, `h24Str`, `saveFromUI` and `stagePoint`

What it got right:
- It followed the output format exactly; the Docker files are correct.
- It checks every loaded setting and falls back to the default when one is invalid.
- The WMO weather-code table is complete, and the night-schedule logic handles the range across midnight correctly.
- The week start uses `Intl.Locale` week info with a fallback.
- City search is debounced at 300 ms and the city name is HTML-escaped.
- The hand angles are correct, and the settings sheet looks good.

## Scorecard (patched version, since the original runs nothing)

| Area | Reference | Inkling 2 Mini |
|---|---|---|
| Runs as written | ✅ | ❌ syntax error, black screen |
| Face 1 dial | ✅ StandBy frame | ⚠️ round dial correct, but the other faces overlap it |
| Face 2 split | ✅ | ❌ not reachable (faces overlap or slide off screen) |
| Face 3 digital | ✅ | ❌ not reachable |
| Hands / sweep | ✅ | ✅ face 1; ⚠️ the split dial jumps once a second |
| Weather | ✅ | ⚠️ renders, but always "stale" and overwrites the calendar |
| Calendar | ✅ | ⚠️ month title doesn't change |
| Night mode | ✅ automatic | ❌ only on reload or a settings change |
| Burn-in shift / rotation | ✅ | ✅ (not checked visually) |
| Settings + saving | ✅ | ✅ |
| Forced orientation | ✅ | ⚠️ layout rotates, swipes don't |
| Keyboard | ✅ | ✅ keys mapped (faces broken, see above) |
| Code quality | one pass, no dead code | lots of dead and placeholder code |

The reference had several rounds of review with screenshots and feedback (see `git log`). The model had one attempt, so this tests one-shot quality, not the best the model could reach with feedback.

![Landscape](landscape.png)
![Portrait](portrait.png)
![Night](night.png)
