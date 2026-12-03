Send everything below the line as the next message in the same LM Studio chat.

---

I ran your app in Docker and tested it in Chrome at iPhone landscape (852×393) and portrait (393×852) sizes. It doesn't work: the screen is completely black. Here is the test report. Fix every issue below. Keep your reasoning short and spend your tokens on the code.

**Blocking bugs**

1. In `renderSplitClock()`, the line `const hr = clone.querySelectorAll("line")[/* find hands by order */];` is a syntax error. No JavaScript runs at all. Because `#dimOverlay` stays at its CSS opacity of 1, the whole screen is black.
2. In `buildDial()`, the loop `for (const [txt, deg] of numerals) { t = null; }` assigns to an undeclared variable. Under `"use strict"` this throws a ReferenceError and stops the script.
3. The three faces are drawn on top of each other. Every `.face` is `position: absolute; inset: 0` inside `.faces`, so face 1 shows the dial, the split cards and the big digital time all at once. When `.faces` slides with `translateX(-100%)`, all three move off screen together, so faces 2 and 3 are blank. The faces must sit side by side, each exactly one stage wide, so that `translateX(-i * 100%)` shows exactly face i.

**Functional bugs**

4. Night mode on "auto" never switches by itself. `updateNightMode()` only runs at load and when a setting changes. It has to switch at the start and end times while the app stays open.
5. `fetchWeather()` writes into `#splitWidget` even when the calendar is the selected widget. So every 15 minutes, and on a °C/°F change, the weather replaces the calendar.
6. Fresh weather is labelled "stale" after any re-render, because `renderSplitWidget()` always goes through `renderWeatherFromCache()`, which passes `stale = true`. Only mark it stale when the last fetch failed or the data is more than 30 minutes old.
7. The calendar's ‹ › buttons change the day grid but not the month title.
8. Double-tap to swap sides:
   - On desktop, both the `dblclick` handler and the two-tap detector in `setupDbl()` call `cycleSide()`, so it swaps twice and nothing changes.
   - `#faces` calls `setPointerCapture` in its own `pointerdown`, after the half did, so the halves may never get their `pointerup`. Make sure vertical swipes and double-taps on each half work, while horizontal swipes still change the face.
9. `renderSplitClock()` runs every second and rebuilds the split clock's DOM each time, so the split dial's second hand jumps instead of sweeping. Build the view once, when it changes. Each frame, only update the hand transforms or the text.
10. When the orientation setting rotates the stage, swipe directions aren't rotated with it. `stagePoint()` is written but never used.

**Clean-up**

11. Remove the dead and placeholder code:
    - `waitCheck()`, the `html = html; // placeholder guard` line, and the unused first `html` string in `renderCalendar()`
    - `rotationFace2`, `frame`, `frameTickOnly`, `fmtDigital`, `h24Str`, `digitalText`, `saveFromUI` and `tickEls`
    - the `|| true` in `startClock()`
    - the unused `size` line in `fitDigital()`

**Don't change** what already works: the settings panel and how settings are saved, the WMO weather table, the night-schedule maths, the week-start logic, the city search and the Docker files.

**Output:**
- A list of the changes, at most 15 lines.
- Then the complete corrected `index.html` in one `html` code block, exactly as before. No "...", no "unchanged" and no placeholders: the whole file, from `<!DOCTYPE html>` to `</html>`.
- Don't repeat the `Dockerfile` or `docker-compose.yml`.
