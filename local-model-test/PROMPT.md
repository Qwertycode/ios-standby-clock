Copy everything below the line into LM Studio as one message.

---

You are a senior front-end engineer. Build a complete, working web app in this one response. Keep your reasoning short and spend your tokens on the code.

# What to build

"Nightstand Clock": an always-on, full-screen bedside clock web app for an iPhone lying on its side on a charger. It works like the iOS 17 StandBy mode, but it never turns the screen off. Use a pure black background, large white and grey clock faces, and an orange second hand. It must look polished and calm, like a native app, not like a web page.

# Hard constraints

- Write exactly 3 files:
  1. `index.html`: all HTML, CSS and JS inline. Vanilla JS only. No frameworks, build step, CDN, web fonts or image files. Use the system font (`-apple-system, system-ui, sans-serif`). Icons can be emoji or inline SVG.
  2. `Dockerfile`: `FROM nginx:alpine`, copy `index.html` to `/usr/share/nginx/html/`.
  3. `docker-compose.yml`: one service named `clock`, `build: .`, port `"8081:80"`.
- `docker compose up --build`, then opening http://localhost:8081, must work with no further steps.
- No console errors in the latest Safari (iOS) and desktop Chrome.
- Write complete code: no placeholders, no "// rest of the code", no TODOs. Aim for 700 to 1300 lines in `index.html`.

# Features

1. **Three faces**, switched by a horizontal swipe (touch and mouse drag), with a small page-dots indicator that fades out after 2 s:
   - **Face 1, full-screen analog dial.** The dial fills the screen height. 60 minute ticks with every 5th tick longer and brighter, big numerals 12, 3, 6 and 9 only. White hour and minute hands with rounded ends, a thin orange second hand with a short tail, and a small orange centre dot. Show the short weekday and day number (for example "MON 9", localised) inside the dial on the horizontal line between the centre and the 3.
   - **Face 2, split face.** One half is a clock and the other half is a widget, each in its own rounded dark-grey card (`#1c1c1e`).
     - Swipe up or down over the clock half to cycle the clock view: round dial, square dial (rounded square with ticks), digital (HH:MM).
     - Swipe up or down over the widget half to cycle the widgets: Weather, Calendar.
     - Double-tap either half to swap which side the clock is on.
     - In portrait, stack them: clock on top, widget below.
   - **Face 3, big digital clock.** HH:MM as large as fits the width, thin weight, with the localised long date small underneath.
2. **Analog hands are SVG.** Rotate them with the SVG `transform="rotate(angle cx cy)"` attribute, not CSS transforms (CSS `transform-origin` on SVG is unreliable in iOS Safari). The second hand either sweeps smoothly (`requestAnimationFrame`) or ticks once per second, chosen in settings.
3. **Weather widget** using Open-Meteo (free, no API key):
   - Forecast: `https://api.open-meteo.com/v1/forecast?latitude=..&longitude=..&current=temperature_2m,weather_code,wind_speed_10m,is_day&daily=temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=1` (add `&temperature_unit=fahrenheit` for °F).
   - City search: `https://geocoding-api.open-meteo.com/v1/search?name=..&count=5&language=..&format=json`.
   - Show the city name, a big temperature, a condition icon and label mapped from the WMO `weather_code` (clear, partly cloudy, fog, drizzle, rain, snow, thunderstorm; use a moon instead of a sun at night), today's high and low, and wind.
   - Refresh every 15 minutes. Cache the last result in `localStorage` and show it (marked as stale) when offline.
   - If no location is set yet, the widget shows "Set a city in settings".
4. **Calendar widget.** Month name and year, weekday initials, a 6-row day grid with today in an orange filled circle. Faint ‹ and › buttons change the month; after 60 s with no input it returns to the current month. The week starts on the day that's usual for the user's locale (use `new Intl.Locale(navigator.language).weekInfo` or `.getWeekInfo()` when available, else Monday), or the day chosen in settings.
5. **Night mode.** Between a start and end time (default 22:30 to 07:00, so the range crosses midnight), everything turns dim red: text, ticks, hands and cards. Modes: auto (by schedule), always on, off. Implement all colours as CSS custom properties so night mode recolours every face just by switching a class on `<body>`.
6. **Burn-in protection.**
   - Every N seconds (default 60), move the whole stage by a random offset of up to ±P px (default 8) with a slow 2 s transition.
   - Optionally rotate the widget on face 2 every N minutes (default 10, 0 = off) and rotate through the faces every N minutes (default 0 = off).
7. **Keep the screen on** with `navigator.wakeLock.request('screen')`. Re-request it on `visibilitychange` and every 60 s if it was released. If the API is missing, say so in the settings panel.
8. **Settings.**
   - A tap anywhere shows a small ⚙︎ button in a corner for 4 s. Tapping it opens a dark, scrollable settings panel over the clock, with a close button. Taps on the clock must not trigger it while swiping.
   - Settings:
     - Orientation: follow the phone / always landscape / always portrait. Force it by rotating the stage 90° with CSS when the screen's orientation doesn't match, so it works with the phone's rotation lock on.
     - 24-hour time.
     - Show second hand; smooth sweep.
     - Day brightness and night brightness (sliders; dim with an opacity or a black overlay).
     - Night mode (auto / on / off), start time, end time.
     - Weather: city search with suggestions as you type (debounced, 300 ms), a "📍 My location" button (geolocation), and units °C / °F.
     - Week starts: auto / Sunday / Monday / Saturday.
     - Rotate widgets every N min; rotate faces every N min.
     - Pixel shift every N s; pixel shift range in px.
   - Save all settings, plus the current face, widget and clock view, in `localStorage` under one key, merged over the defaults on load. A corrupt value must not break the app.
9. **Layout.**
   - Full screen, no scrolling or overscroll bounce, `100dvh`, `viewport-fit=cover`.
   - Keep content clear of the notch, Dynamic Island and home indicator with `env(safe-area-inset-*)`.
   - Size everything relative to the clock area, so it fills an iPhone in landscape (852×393), an iPhone in portrait (393×852) and a desktop browser window. Re-layout on resize and on orientation change.
   - Disable text selection, the iOS tap highlight and double-tap zoom.
10. **Home Screen app tags** in `<head>`: `apple-mobile-web-app-capable`, `mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style` set to `black-translucent`, `theme-color` black, and a title.
11. **Keyboard (desktop).**
    - ← / → previous / next face; 1, 2, 3 jump to a face.
    - ↑ / ↓ previous / next widget; Shift+↑ / ↓ cycle the split face's clock view; Shift+← / → put the clock on the left / right.
    - [ and ] previous / next calendar month.
    - S opens / closes settings; F toggles full screen; Esc closes settings.
12. **Localisation.** All dates, weekday and month names come from `Intl` / `toLocaleDateString` with `navigator.language`. 12h or 24h follows the setting.

# Output format

1. A plan of at most 10 lines.
2. The three files, each exactly like this:

### `index.html`
```html
...
```

### `Dockerfile`
```dockerfile
...
```

### `docker-compose.yml`
```yaml
...
```

Write nothing after the last file.
