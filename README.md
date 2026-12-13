# Notion Widgets

Custom widgets built for the **Dark XP Student Planner** Notion template.
Hosted on GitHub Pages — embed using Notion's `/embed` block.

The [`business/`](business/) folder holds widgets for **any business Notion template** — invoices, billable hours, QR codes, GST / VAT, pricing, sales goals, loans and currency. See [Business widgets](#-business-widgets) below.

---

## 🔗 Widget Links

| Widget | Link |
|--------|------|
| 🌦 Weather | https://adrisol-studio.github.io/notion-widgets/widget-weather.html |
| 🕰 Flip Clock | https://adrisol-studio.github.io/notion-widgets/widget-flip-clock.html |
| ⏱ Pomodoro Timer | https://adrisol-studio.github.io/notion-widgets/widget-pomodoro.html |
| 🌄 Scenic Pomodoro | https://adrisol-studio.github.io/notion-widgets/widget-pomodoro-scenic.html |
| 🎵 Music Player | https://adrisol-studio.github.io/notion-widgets/widget-music-player.html |
| 🌧 Matrix Rain | https://adrisol-studio.github.io/notion-widgets/widget-matrix.html |
| 🗓 Timetable | https://adrisol-studio.github.io/notion-widgets/widget-timetable.html |
| 🎓 GPA Calculator | https://adrisol-studio.github.io/notion-widgets/widget-gpa.html |
| 🎧 Ambient Sounds | https://adrisol-studio.github.io/notion-widgets/widget-sounds.html |
| 🫧 Breathe | https://adrisol-studio.github.io/notion-widgets/widget-breathe.html |
| ❝ Daily Quote | https://adrisol-studio.github.io/notion-widgets/widget-quote.html |
| 🕒 Clock | https://adrisol-studio.github.io/notion-widgets/widget-clock.html |
| 🧮 Calculator | https://adrisol-studio.github.io/notion-widgets/widget-calc.html |
| ⚛️ Periodic Table | https://adrisol-studio.github.io/notion-widgets/widget-periodic.html |
| ❞ Citations | https://adrisol-studio.github.io/notion-widgets/widget-cite.html |
| 📖 Dictionary | https://adrisol-studio.github.io/notion-widgets/widget-dictionary.html |
| 🔊 Read Aloud | https://adrisol-studio.github.io/notion-widgets/widget-read-aloud.html |
| ⚗️ Equation Balancer | https://adrisol-studio.github.io/notion-widgets/widget-equation.html |
| 🐍 Python | https://adrisol-studio.github.io/notion-widgets/widget-python.html |

---

## 📐 Recommended Embed Sizes

| Widget | Mode | Width | Height |
|--------|------|-------|--------|
| Weather | Full (hourly + 7-day) | 520px | 350px |
| Weather | Compact (current only) | 340px | 190px |
| Flip Clock | Standard (4-tile) | 500px | 220px |
| Flip Clock | Compact (2-tile) | 320px | 200px |
| Pomodoro Timer | — | 420px | 620px |
| Scenic Pomodoro | — | 640px | 360px |
| Music Player | Full (Spotify / YouTube) | 420px | 460px |
| Music Player | Compact (Spotify only) | 420px | 140px |
| Matrix Rain | — | any | any |
| Timetable | Full (Today / Week) | 520px | 600px |
| Timetable | Narrow | 340px | 520px |
| GPA Calculator | Full | 560px | 640px |
| GPA Calculator | Narrow | 340px | 560px |
| Ambient Sounds | Full | 560px | 560px |
| Ambient Sounds | Narrow | 340px | 720px |
| Breathe | — | 420px | 520px |
| Breathe | Compact | 360px | 300px |
| Daily Quote | Banner | 600px | 260px |
| Daily Quote | Small | 320px | 220px |
| Clock | Banner | 600px | 240px |
| Clock | Square (analog) | 320px | 340px |
| Calculator | Scientific (phone-style) | 380px | 620px |
| Calculator | Scientific (wide) | 620px | 420px |
| Calculator | Basic | 300px | 400px |
| Calculator | Graph | 640px | 520px |
| Calculator | Matrix | 600px | 600px |
| Calculator | Statistics | 560px | 620px |
| Calculator | Programmer | 380px | 620px |
| Periodic Table | Table | 900px | 620px |
| Periodic Table | List / Molar mass | 380px | 600px |
| Citations | Wide (form + preview side by side) | 860px | 640px |
| Citations | Narrow | 380px | 640px |
| Dictionary | Wide (reading + definition side by side) | 760px | 600px |
| Dictionary | Narrow | 380px | 640px |
| Read Aloud | — | 560px | 600px |
| Equation Balancer | Wide | 900px | 600px |
| Equation Balancer | Narrow | 380px | 700px |
| Python | Wide (code + output side by side) | 960px | 560px |
| Python | Narrow | 600px | 640px |

---

## 📁 Files

- `widget-weather.html` — Live weather widget powered by Open-Meteo (free, no API key, CORS-enabled). Settings include:
  - **Location** — city search plus a multi-city switcher: save up to 5 cities and switch instantly via tabs on the widget; each city's data is cached so switching back is instant, with a silent background refresh when stale; if a refresh fails (e.g. Wi-Fi drops) the last weather stays on screen and it refreshes again once you're back online
  - **Units** — °C or °F
  - **Forecast Days** — 3, 5, or 7 day outlook
  - **Layout** — Full (current conditions + scrollable hourly strip + daily forecast) or Compact (current conditions only)
  - **Day Labels** — Short (Mon) or Full (Monday)
  - **Theme** — Light or Dark, with per-theme background and text colour palettes plus full HSV custom colour pickers
  - **Display toggles** — Ambient gradient background, Hourly strip, Air quality (AQI), Feels-like temp, Rain chance, Forecast rain %, Dates, Condition text, Animated icons, Greyscale icons
  - **Zoom** — 50 – 160 % scale; the widget always shrinks to fit its embed, so nothing (including the gear) is ever cut off
  - **Adapts to the device** — works in the Notion mobile app: bigger tap targets on touchscreens, slightly narrower tiles on phones so 5–7 days fit, **swipe left / right to switch saved cities** (also in Compact), and a settings popup that fits small screens
  - **Multi-model consensus** — blends five forecast models (ECMWF, GFS, ICON, GEM, JMA) and takes the median of every value, so one outlier model can't show a false storm
  - **Smart rain detection** — weather codes are reconciled against actual precipitation amount (mm) and cloud cover, so dramatic icons and the rain chip only appear when rain is genuinely forecast
  - Custom inline-SVG weather icons (clear/cloud/fog/drizzle/rain/snow/thunder, day & night variants) with optional CSS animation; location-local clock; "Weather by Open-Meteo" attribution (CC BY 4.0)
  - **Explains itself** — point at any hour or day (or long-press on a phone) for its conditions, feels-like temperature, rain chance and millimetres; the temperature, AQI, rain chip and city tabs have tips too; one-time notes the first time you open it, save a second city, hit the 5-city limit or turn on Ambient; **? How it works** in Settings explains the readings, where the forecast comes from, cities and every setting. Esc now closes Settings

- `widget-flip-clock.html` — Flip clock with Standard (4-tile) and Compact (2-tile) modes. Settings include:
  - **Fonts** — Anton, Bebas Neue, Oswald, JetBrains Mono, Squada One, Chakra Petch
  - **Tile presets** — 7 built-in colour presets (Charcoal, Obsidian, Nord, Coffee, Cyber, Gold, Parchment) + custom colour picker
  - **Colour pickers** — separate controls for tile, number, and date/day colours; the **number** and **date** swatch palettes adapt to the selected theme so the colours always contrast the background they sit on (custom colour stays available in both themes)
  - **Motion** — Smooth, Mechanical, Minimal, or Instant flip animation with physics-quality 3D perspective, depth gradient shading, and cast drop shadows on the rotating flap
  - **Theme** — Light or Dark
  - **Format** — 12 HR or 24 HR
  - **Display** — Day & Date, Date only, Day only, or None
  - **Zoom** — 50 – 150 % scale; the clock always shrinks to fit its embed, so the tiles, gear and date are never cut off
  - **Tile presets keep the numbers readable** — picking a light tile (Parchment) under white numbers, or a dark tile under black ones, switches the numbers to black / white
  - **Adapts to the device** — works in the Notion mobile app: bigger tap targets on touchscreens and a settings popup that fits small screens; the time re-syncs instantly when you come back to the tab
  - Responsive layout for narrow embeds; gear icon auto-adapts to tile brightness
  - **Explains itself** — point at the time, AM/PM, the date or ⚙ (or long-press on a phone) for a short tip; a one-time note shows where ⚙ is, and another explains when a tile preset switches the numbers to black or white; **? How it works** in Settings covers reading it and every setting. Esc closes Settings or the guide

- `widget-pomodoro.html` — Pomodoro timer with focus/break cycles and session tracking. Settings include:
  - **Theme** — Auto (follows your system), Dark or Light
  - **Widget Color** — per-theme background swatches plus a custom colour picker
  - **Accent Color** — preset swatches plus a custom colour picker (the white swatch turns black in light theme so the ring stays visible)
  - **Glow** — adjustable ring glow intensity slider
  - **Ring Style** — Smooth or Segmented progress ring
  - **Durations** — Focus, Short Break, and Long Break lengths (1 – 180 minutes)
  - **Sessions** — number of sessions per cycle (default 4, up to 12)
  - **Auto Start** — when a phase ends it is recorded and the next session/break starts by itself; with it off, the timer counts overtime (+MM:SS) until you press stop
  - **Sound** — toggle notification sound on/off, with volume slider
  - **Zoom** — 50 – 150 % scale; the card always shrinks to fit its embed
  - Accurate in background tabs — the countdown follows the real clock, and a running timer carries on after a reload
  - Session history panel grouped by month and day, with editable entries (1 – 480 min); deleting a whole month or day takes two taps; dots indicator shows cycle progress
  - **Adapts to the device** — works in the Notion mobile app: bigger tap targets on touchscreens, history edit / delete buttons always visible on touch, and number fields that don't trigger iPhone zoom
  - **Explains itself** — point at the time (including what +MM:SS overtime means), the ring, the session dots, ▶ / ↺ (reset still saves your focus time) or a mode tab (or long-press on a phone) for a short tip; one-time notes the first time you open it, reach overtime, save a session or earn a long break; **? How it works** in Settings covers the timer, overtime, history and every setting. Esc closes History, Settings or the guide

- `widget-pomodoro-scenic.html` — Scenic Pomodoro inspired by studywithme.io: a full-bleed animated background with minimal white UI floating on top (no card or border). Fonts are Fredoka (timer digits) + Quicksand (UI). Settings include:
  - **Background** — 19 built-in scenes drawn in inline SVG (no image files), grouped by the motion they use: **Pan** (Ocean, Forest, City Skyline, Autumn Forest, Lavender Field, Countryside, Desert Dunes, Mountain Valley, Winter Village), **Zoom** (Night, Sakura, Snowy Peaks, Dreamy Clouds, Lily Pond, Rainy Lake), **Ken Burns** (Sunset, Misty Lake, Starry Sky) and **Cinemagraph** (Noir, a rainy street). Switching backgrounds crossfades smoothly
  - **Living scenes** — every built-in scene has gentle ambient motion matched to it: rain and puddle splashes, snowfall, cherry-blossom petals, falling leaves, twinkling stars, fireflies, drifting mist, sparkles on water, blowing sand. It runs on the GPU so it stays smooth for a whole session, and switches off for custom backgrounds and for anyone whose device is set to reduce motion
  - **Custom background** — paste any image or video link (.mp4 / .webm / .mov…) and toggle **Use custom background**; pick its motion (Ken Burns, Pan, Slow zoom or Static). A video that fails to load falls back to the built-in scene
  - **Overlay darkness** — 0 – 60 % tint over the scene for text legibility
  - **Zoom** — 70 – 130 % scale of the floating UI; it always shrinks to fit the embed
  - **Durations** — Pomodoro (1 – 180), Short Break and Long Break (1 – 120) lengths in minutes
  - **Sequence** — Pomodoros before a long break (2 – 8) and an **Auto-start next** toggle
  - **Sound** — Bell, Chime, Soft, or None alert (Web Audio, no files), with a play-on-end toggle, volume slider, and Test button
  - **Controls** — start / pause, skip to the next session, reset; keyboard shortcuts: Space start / pause · R reset · S skip · 1 / 2 / 3 modes · Esc closes settings
  - Timestamp-based countdown that stays accurate across tab throttling, and a running timer (with its session dots) carries on after a reload or switching Notion pages; session dots under the mode pills fill as focus sessions complete; dark settings modal with General / Timers / Sounds tabs
  - **Adapts to the device** — works in the Notion mobile app: bigger tap targets on touchscreens, fields that don't trigger iPhone zoom, and on narrow embeds the settings tabs move to the top so the options get the full width
  - **Explains itself** — point at a mode pill, the session dots, the time, start, skip (a skipped pomodoro still counts) or reset (or long-press on a phone) for a short tip, with its keyboard shortcut on a computer; one-time notes the first time you open it, finish a pomodoro or skip one; **? How it works** (next to ✕ in Settings) covers the timer, backgrounds, timers & sounds and every shortcut

- `widget-music-player.html` — Embedded Spotify or YouTube player. Settings include:
  - **Theme** — Auto (follows your system), Minimal, Dark, OLED, Mono
  - **Ambient Glow** — pulsing glow effect on the player card
  - **Zoom** — 50 – 150 % scale; the card always fits its embed, so nothing is cut off
  - **Link** — paste any Spotify link (playlist, album, track, episode, podcast) or YouTube / YouTube Music link — videos, playlists, Shorts and Live links; a start time in the link (`?t=90` or `t=1m30s`) is kept
  - **Spotify View** — toggle between Compact (80px) and Full (400px) player
  - **Presets** — built-in focus presets plus your own saved ones (saving the same link again just renames it); removed built-ins can be restored; recent links history shows preset names
  - **Adapts to the device** — works in the Notion mobile app: bigger tap targets on touchscreens, link fields that don't trigger iPhone zoom, settings popup that fits narrow embeds
  - Switches automatically between Spotify and YouTube embed based on the pasted URL; `?instance=name` keeps several copies on one page separate
  - **Explains itself** — point at any header button, the link box or a recent link (or long-press on a phone) for what it does; one-time notes the first time you open it, play Spotify (full songs need you signed in to Spotify, otherwise 30-second previews), play YouTube (some videos can't play on other sites) or save a preset; **? How it works** in Settings covers links, the buttons and every setting

- `widget-matrix.html` — Fullscreen Matrix-style digital rain. Settings include:
  - **Theme** — Auto (follows your system), Dark or Light canvas background
  - **Style** — Bold or Normal characters
  - **Characters** — Matrix (カナ), Alpha (ABC), Binary (01), Digits (123), Glitch (!@#), or Chaos — picked from a tile grid that previews a sample character
  - **Colour** — 6 theme-aware preset swatches (bright tones on the dark theme, deeper tones on the light theme) plus a full HSV custom colour picker; switching theme migrates the choice by index so the rain stays visible
  - **Speed** — 1 – 4 (step 0.25)
  - **Font Size** — 8 – 20 px (step 1)
  - **Trail Length** — 2 – 14 (step 1)
  - Settings panel opens in the top-left corner with no overlay so live changes are visible behind it
  - Fills any embed size; settings accessible via gear icon (always visible on touchscreens), Esc closes the panel
  - **Adapts to the device** — characters are drawn at the screen's real resolution, so they stay sharp on phones and Retina screens; the settings panel fits narrow embeds
  - **Link options** — `?charset=katakana|latin|binary|numbers|symbols|mixed&theme=dark|light&color=00ff41&speed=1-4&size=8-20&trail=2-14`; values that aren't valid are ignored
  - **Explains itself** — in Settings, point at a character set, the theme, colour, speed, size or trail (or long-press on a phone) for what it does; a one-time note shows where ⚙ is; **? How it works** in Settings covers what you're seeing, every setting and the link options (which apply on every load)

- `widget-timetable.html` — Class timetable in the Dark XP look (Dark, Light or Auto). Features:
  - **AI import** — the widget provides a ready-made prompt; paste it into Claude, ChatGPT or Gemini with a photo of your timetable, paste the JSON reply back, preview it (bad rows are listed and skipped), then **Replace all** or **Add to current**. Holiday dates shown on the timetable come through too
  - **Today view** — a Now / Next card with a live XP-style progress bar and time left, free time between classes, "First up", "Done for today" and the next class on another day; step through other days with the arrows
  - **Week view** — colour-coded grid with a current-time line, side-by-side overlapping classes, weekends shown automatically only when needed
  - **Holidays & exam weeks** — date ranges; holidays clear the timetable for those days, exam weeks show a banner; next holiday countdown in the footer
  - **Per-class extras** — sticker (40 built in), colour, note, room, teacher, type; **cancel a class for one day** without editing the timetable
  - **Week A / Week B** for alternating timetables (switched on automatically when the AI import finds one)
  - **Attendance link** — paste your Notion "Today's Attendance" page link and a **Log attendance** button appears during class
  - **Portable link** — packs the whole timetable into the embed link (`#d=…`), so the same timetable shows on every device; plus copy-backup / restore
  - **Adapts to the device** — detects touch vs mouse and the embed's own width (phone / tablet / desktop), so it also works in the Notion mobile app: bigger tap targets on touch, swipe left / right between days, long course names wrap on phones, the week grid scrolls sideways on phones (opening on today, with hours and day names pinned), and form fields don't trigger iPhone zoom
  - **Safe with your data** — if the browser won't let the embed save (private mode, blocked storage) a warning points you to the portable link; the same widget open in two tabs stays in sync instead of overwriting each other
  - **Keyboard friendly** — every button, class and colour is reachable with Tab, opens with Enter / Space, panels close with Esc and return focus where you were
  - **Samples** — try it before importing: a hypothetical **B.Tech CSE** 3rd-semester timetable (Mon–Sat, labs, tutorials, mid-sem exams + a winter break) or a **General college** timetable
  - **Explains itself** — point at the class happening now, the progress bar, a free gap, a holiday or exam banner, Week A/B, a cancelled class and more (or long-press on a phone) for a short tip; one-time notes the first time you open it, cancel a class, add a holiday, import with AI or switch to Week; **? How it works** in Settings covers adding classes, AI import, cancelling, holidays, Week A/B and moving your data between devices
  - Accent colour, 12 / 24 h, week starts Mon / Sun, zoom 70 – 140 %; `?instance=name` keeps several copies on one page separate

- `widget-gpa.html` — GPA / CGPA calculator with a Notion-native minimal look: Notion's own dark grey (#191919) or white page colours (or Auto), clean Inter type with large numbers, a thin progress bar with your target marked on it, and flat cards; accent colours from Notion's palette (mint by default, blue, purple, orange, pink, yellow) or custom. Features:
  - **Grading scales** — **4.0 GPA** (A+ … F with +/-, the default), **10-point CGPA** (O, A+, A, B+, B, C, P, F) or **Percentage** (marks out of 100); switching scale keeps course names and credits and asks before clearing grades
  - **Semesters & courses** — add semesters and courses and edit them in place; semester GPA (SGPA) and cumulative GPA (CGPA) update as you type, weighted by credits. Courses without a grade yet count as **in progress**; **W** (withdrawn) is left out. Enter moves to the next field and adds a new course at the end of a row; deleting a course or semester can be undone
  - **Earlier record** — start from a previous GPA plus the credits it covers instead of typing every old course
  - **Target planner** — the average you need across your remaining credits to reach a target GPA (defaults to your in-progress credits), shown in letters too ("between B+ and A-"), with "already safe" / "not reachable" answers and the target marked on the progress bar
  - **Final exam** — what you need on a final to finish a course with the grade you want, plus a quick table for 90 / 80 / 70 / 60 %
  - **Portable link** (`#d=…`), copy-backup / restore, a warning when the browser won't let the embed save, and two open copies stay in sync
  - **Adapts to the device** — course rows stack on phones, bigger tap targets on touch, fields that don't trigger iPhone zoom, and a compact header so Settings stays on screen in narrow embeds at any zoom; keyboard friendly throughout
  - Accent colour, 2 or 3 decimals, zoom 70 – 140 %, sample grades for each scale; `?instance=name` keeps several copies on one page separate
  - **Explains itself** — point at the GPA, a semester’s GPA, the course table, the target planner, the final-exam table and more (or long-press on a phone) for a short tip on how it’s worked out; one-time notes the first time you open it, enter a grade or open the final-exam calculator; **? How it works** in Settings explains the maths on every scale, the planner, the final calculator and how to move your data between devices

- `widget-sounds.html` — Ambient sound mixer with a Notion-native base (Notion's dark grey / white, Inter) and its own mood: soft glowing tiles, each sound in its own colour, with little level bars while it plays. Features:
  - **Eight sounds** — Rain, Thunder, Wind, Waves, Fire, Café, Brown noise and Pink noise, all **made live in the browser** (Web Audio) — no audio files, nothing downloaded, works offline. Rain has drops, fire crackles and pops, thunder rolls in now and then, waves swell and break, the café has cups clinking
  - **Mix freely** — tap a sound to switch it on, each with its own volume; levels are balanced so the same slider position sounds equally loud, and a limiter keeps big mixes from distorting
  - **Play / pause** with gentle fades (or instant), **master volume**, **Space** to play / pause
  - **Sleep timer** — 15 / 30 / 45 / 60 / 90 min with a countdown in the header; the last seconds fade out, then it pauses
  - **Mixes** — Rainy café, Cozy cabin, Thunderstorm, Ocean breeze, Deep focus, Library hush, plus up to 20 of your own (save, rename by saving again, delete with undo)
  - Opens paused with your last mix ready (browsers only allow sound after a tap) and tells you if the browser blocked sound; a warning if the browser won't save your mix; two open copies share settings and saved mixes
  - **Adapts to the device** — 4 / 3 / 2 / 1 columns by width, bigger sliders and buttons on touch, keyboard friendly; accent colour, Auto / Dark / Light, zoom 70 – 140 %; `?instance=name` keeps several copies separate
  - On iPhone, the silent switch also mutes web audio — turn it off if you hear nothing
  - **Explains itself** — point at a sound (what it is and what it’s good for), a mix (what’s in it), the volume or the sleep timer (or long-press on a phone) for a short tip; one-time notes the first time you open it, save a mix or set a timer; **? How it works** in Settings covers mixing, every sound, mixes, the sleep timer and the keys

- `widget-breathe.html` — Guided breathing with a Notion-native base and its own calm mood: a glowing orb that grows as you breathe in, holds, and shrinks as you breathe out, with the phase and a countdown inside it and a ring that fills as the session goes on. Features:
  - **Patterns** — Box (4-4-4-4), 4-7-8, Calm (4-6), Coherent (5.5-5.5) and **Custom** (breathe in / hold / out / hold, half-second steps)
  - **Sessions** — 1, 3, 5 or 10 minutes, or open-ended; a session always ends on a whole breath (3 min of Box = 11 breaths), then shows "Well done" with the time and breath count
  - **Start / Pause / Resume / Reset** — pausing keeps your exact place; Space starts / pauses, R resets; pattern and length lock during a session
  - **Soft tone** on each phase (rising for in, falling for out, a quiet tick for holds) with its own volume, and an optional **phone vibration**
  - **Today** minutes and a **day streak** (days with at least 1 minute), kept on this device
  - **Orb colours** — Aurora, Ocean, Sunset, Forest, Mono (dark text on the light orbs so the countdown stays readable); Auto / Dark / Light; solid or **transparent** background (your Notion page shows through — set the theme to match Notion); zoom 70 – 140 %; hide the countdown numbers if you prefer
  - **Calm for everyone** — respects "reduce motion" (the orb brightens and dims instead of changing size); screen readers hear only the phase changes, not every second
  - **Explains itself** — point at the orb, a pattern, a session length or "Today" (or long-press on a phone) for a short tip; one-time notes the first time you open it, start, pick Custom or finish a session; **? How it works** in Settings explains every pattern, the history and the keys
  - **Adapts to the embed** — the orb sizes itself from both width and height; short embeds move the session length into Settings and drop the small line under the orb; touch-sized buttons; keyboard friendly; `?instance=name` keeps copies separate

- `widget-quote.html` — Quote of the day with a Notion-native base and its own mood: type first — the quote is set large and sizes itself to fit any embed, with an accent quote mark. Features:
  - **Thousands of sourced quotes from the internet** — with internet the quotes come from [Wikiquote](https://en.wikiquote.org): “All quotes” opens each day with Wikiquote’s Quote of the Day, and ‹ › fetch more from 100 respected writers, scientists, leaders and thinkers across Study, Motivation, Wisdom, Calm and Literary. Only quotes listed with a source are used — never those Wikiquote marks as attributed, disputed or misattributed — and lines that need a scene to make sense or use harsh language are filtered out. Fetched pages are cached; without internet (or with “Built-in only”) the **52 built-in quotes** are used
  - **About this quote** (tap the author or ⓘ) — where it really comes from, with an honest label (✓ Documented / Translated / Sourced, Reported, From the film, Traditional, Attributed); a short biography and photo of the person from [Wikipedia](https://en.wikipedia.org); for the built-in quotes a hand-written “What it means”, “In real life” example and “Try this” (in `quote-info.json`, loaded only when needed); otherwise a “Think about it” question; and **My thoughts**, a note saved with each quote. Credits: Wikiquote / Wikipedia, CC BY-SA 4.0
  - **Source under the author** (can be hidden) and **“Built-in: documented only”** to hide built-in quotes whose origin can’t be confirmed
  - **New quote every day** (the same one all day), **every hour**, or **every visit**; **previous / next** (also ← / → keys and swiping on phones), **♥ favourites** (internet quotes too), **copy** (with a select-and-copy fallback when the embed blocks the clipboard)
  - **Your own quotes** — add (with an optional source), edit, delete with undo, or **paste a list** ("Quote — Author" per line, or a CSV with a Quote,Author header such as the planner's quotes.csv); duplicates are skipped
  - **Looks** — Modern, Serif or Handwritten type; Plain, soft Glow, Card or **Transparent** background (your Notion page shows through — set the theme to match Notion); centred or left-aligned; accent colour; text size 70 – 140 %; Auto / Dark / Light
  - **Adapts to the embed** — text fits from tiny 260 × 160 boxes to wide banners; touch-sized buttons; keyboard friendly (I opens About); two open copies share favourites and your quotes; `?instance=name` keeps copies separate
  - **Explains itself** — tips on hover / long-press, one-time notes the first time you use a feature, and **? How it works** in Settings

- `widget-clock.html` — A minimalist clock with a Notion-native base and its own quiet mood: lots of space, thin type, one small accent. Out of the box it is just the time and the date; everything else is optional. Features:
  - **Layouts** — by default the greeting sits above the time, the date under it, then the time zones and the progress line (the original arrangement); the analog clock can instead put the greeting, date and time zones in a panel right or left of the dial (wide embeds)
  - **Your own layout** — ✎ Edit layout lets you drag anything anywhere and resize it from the corner, like Canva. Help to line things up: pink guides snap items to the centre, margins and each other; equal-gap markers when an item sits between two others; resizing snaps to edges and to other items' width / height; an optional grid. Click to select, Shift / Ctrl-click to pick several and move them together; **align** left / centre / right / top / middle / bottom (to the widget, or to each other) and **space evenly** across or down. Hold Alt to drag without snapping; arrow keys move (Shift 5%, Alt 0.2%), + / − resize, Ctrl+A selects all, **Undo** / Ctrl+Z steps back. × hides an item and the bar brings it back; the bar can be dragged out of the way by its grip. Wide and tall embeds keep separate layouts (a phone uses the tall one); Reset returns to the automatic layout, and Settings → Layout switches between Automatic and My own at any time
  - **Explains itself** — point at anything (or long-press on a phone) for a short tip, e.g. a city clock says whether it is day or night there and how far ahead or behind it is; a one-time note appears the first time you use a feature; and **? How it works** in Settings (and in the layout editor) explains every feature and lists the shortcuts
  - **Two faces** — **Digital** (thin numbers, inline 10:42 or **stacked**, optional seconds and blinking colon) and **Analog** (hairline hands; dots, lines, 12 · 3 · 6 · 9 or 1 – 12 markers; sweeping, ticking or no second hand; plain, ring or disc dial). Tap or press Enter on the clock to switch
  - **Type** — Modern, Serif, Mono or Rounded in Thin, Light, Regular or Bold
  - **Date** — full, short, numbers or day only, with an optional week number; 12 / 24 hour or automatic from your device
  - **Greeting** — "Good morning / afternoon / evening / night", with your name if you like
  - **More time zones** — up to 3 extra cities with optional labels, showing the time difference and "Tomorrow / Yesterday", as text or as **small clocks** (each city gets its own mini analog dial — filled by day, outlined at night; shorter embeds show the cities as text), placed **below, above, left or right** of the digital clock (left / right move below it in embeds narrower than about 540px) or in the analog side panel; you can also set the main clock to another time zone
  - **Day progress** — a thin line for the whole day or your own hours (e.g. 09:00 – 17:00 study hours, overnight ranges work too) with time left
  - **Ambient colour** — the accent drifts through the day: dawn pink, morning gold, noon blue, sunset orange, night violet; or pick your own accent
  - **Looks** — Auto / Dark / Light; solid, soft glow or **transparent** background (your Notion page shows through — set the theme to match Notion); size 70 – 140 %
  - **Adapts to the embed** — the clock takes the largest size that fits; in very small embeds the extras step aside (time zones first, then the greeting, then the date) so the time always fits; touch-friendly; keyboard friendly; screen readers hear the time once a minute, not every second; respects "reduce motion"; two open copies stay in sync; `?instance=name` keeps copies separate

- `widget-calc.html` — Scientific calculator in Notion's own look (orange accent), with six modes in the header menu: Basic, Scientific, **Graph**, **Matrix**, **Statistics** and **Programmer**. Features:
  - **A real maths engine** (no `eval`): order of operations (−2² = −4), implicit multiplication (2π, 3(4+1), 2√9), missing closing brackets added for you, and clear messages instead of NaN — “Can’t divide by 0”, “Math error” (√ of a negative, tan 90°, …), “Syntax error”
  - **Scientific keys** — sin / cos / tan and their inverses in **degrees or radians** (exact: sin 30° = 0.5, cos 90° = 0), x², x³, xʸ, the y-th root, √, ∛, ln, log, eˣ, 10ˣ, x! (non-whole numbers too), nCr / nPr, |x|, 1/x, π, e, EXP (×10ⁿ) and Ans; **2nd** swaps keys for one press
  - **%** like a phone calculator: 200 + 10% = 220
  - **Answer as you type**; after =, an operator carries on from the answer and a number starts afresh; tap the line to edit it
  - **History** of the last 100 answers (tap to reuse, *Use* to insert) and **memory** (MC · MR · M+ · M−); copy the answer in one tap
  - **Answer format** — Auto, Fixed decimals or Scientific (×10ⁿ), with optional digit grouping
  - **Keyboard** — type sums directly; Enter =, Backspace, Esc clears; on phones the on-screen keypad replaces the system keyboard
  - **Graph** — up to 6 functions of x in their own colours; letters other than x become **sliders** (y = a·sin(bx)); drag to pan, scroll or pinch to zoom; point at a curve to trace it; finds **roots, highs and lows and intersections** for you; copy the graph as a picture
  - **Matrix** — A and B up to 6 × 6: A + B, A − B, A × B, **determinant, inverse, transpose**, A², trace, rank, **RREF**, eigenvalues and **solve AX = B**; answers as fractions where they're exact
  - **Statistics** — paste or type a list for mean, median, mode, standard deviation (sample and population), quartiles and range, with a **histogram and box plot**; or x-y pairs for **r, r² and the line of best fit** on a scatter plot
  - **Programmer** — one number shown in **hex, decimal, octal and binary** at once; 8, 16, 32 or 64-bit two's complement (overflow wraps like a real CPU); AND, OR, XOR, NOT, << , >> and MOD; tap a bit to flip it
  - **Basic / Scientific** switch; the keypad grows and shrinks with the block, sits beside the number pad when wide and becomes a swipeable two-row strip in very short blocks
  - Theme (Auto / Dark / Light), accent, zoom; saved per `?instance=`; two open copies stay in sync
  - **Explains itself** — point at any function key (or long-press on a phone) for what it does, with an example; one-time notes the first time you use trig (degrees or radians?), %, = or memory; **? How it works** in Settings covers the order of operations, every scientific key, history, memory and the keyboard, and each mode gets its own one-time note

- `widget-periodic.html` — Interactive periodic table (blue accent). Works fully offline — all data is in the file. Features:
  - **Table** — the full 18-column layout with the lanthanides and actinides underneath; tiles show number, symbol, mass and name as space allows; point at an element to preview it in the gap at the top, click for everything about it
  - **Colour by** category, **state at any temperature** (slider from 0 to 6000 K — watch elements melt and boil; sublimation and helium handled correctly), block, electronegativity, melting point, density or discovery era; point at a key item to pick that group out
  - **Element details** — atomic mass, group / period / block, state at room temperature, electron configuration (textbook order, [Ar] 3d⁶ 4s²) and electrons per shell, electronegativity, first ionisation energy (eV and kJ/mol), oxidation states, melting and boiling points (°C, K or °F), density (g/L for gases), discovery, everyday uses and a Wikipedia link; step through with ‹ ›
  - **List** — search by name, symbol, number, category (“halogen”) or state (“gas”) and sort by number, name, mass, electronegativity, melting point, density or discovery
  - **Molar mass calculator** — H₂O, Ca(OH)₂, K₄[Fe(CN)₆], CuSO₄·5H₂O, 2H₂O…: total g/mol and each element’s share of the mass, with friendly errors (capital letters, unclosed brackets, unknown symbols)
  - **Data** — PubChem’s periodic table (U.S. National Library of Medicine, public domain), checked by hand: a few discovery years and truncated masses corrected to textbook values; IUPAC spellings (aluminium, caesium) with US spellings searchable
  - **Keyboard** — / to search, arrow keys to move around the table, Enter to open
  - Auto view: the table when there’s room, the list in a narrow block; theme, accent, zoom; saved per `?instance=`
  - **Explains itself** — point at any element for its key facts (and the value being coloured), and at any detail (electronegativity, ionisation energy, electrons per shell…) for what it means; one-time notes for details, the temperature slider and molar mass; **? How it works** in Settings

- `widget-cite.html` — Citation generator (brown accent). Features:
  - **Find a source** — paste a **DOI** (looked up at doi.org, so Crossref, DataCite and arXiv DOIs all work), an **ISBN** (Open Library, then Google Books; the check digit is verified), a **link** or a **title** (Crossref articles and Open Library books to pick from) — or type it in: journal article, book, book chapter, website
  - **Five styles** — APA 7, MLA 9, Harvard (Cite Them Right), Chicago 17 author-date and IEEE — each with its own author lists (& / and / et al. rules, APA’s 21+ authors, Chicago’s 10+), dates, italics, quotes, page ranges (MLA/Chicago 737–38), editions and access dates; the **in-text citation** too
  - **Live preview** as you edit, with “Still needed” for missing details; **Sentence case** / **Title Case** helpers (MLA and Chicago title-case automatically; APA and Harvard get a reminder)
  - **My list** — sorted A–Z (numbered in order for IEEE), same author + year become 2020a / 2020b; switch style and the whole list re-formats; **Copy all** keeps italics for Notion, Docs or Word (with a select-and-copy fallback when the page blocks the clipboard); edit, copy or delete each entry (with Undo); duplicate warning
  - Names and titles that arrive in ALL CAPS are tidied; DOIs keep the case you typed
  - **Backup / Restore** as text; theme, accent, zoom; saved per `?instance=`; two open copies stay in sync
  - **Explains itself** — point at the style picker, search box, author fields or in-text citation (or long-press on a phone) for a tip; one-time notes to check looked-up details, for websites (filled in by hand) and on first save; **? How it works** in Settings covers finding sources, the styles, sentence case, the list and the lookup services

- `widget-dictionary.html` — Dictionary you use by **highlighting words** (blue accent). Features:
  - **Look up** — type a word for its pronunciation (with audio, or the device voice when there's no recording), every meaning grouped by part of speech, examples, synonyms and antonyms (tap one to look it up); ← back through the words you looked at (Alt + ←)
  - **Read** — paste your notes or a reading, then **click any word or highlight a phrase** (up to 4 words) to see its meaning beside the text on wide embeds, or in a sheet from the bottom on narrow ones; on phones, select a word and the meaning appears
  - **Spelling help** — misspelt words ("recieve") get "Did you mean…" suggestions; plurals and verb forms (studies, running) fall back to the base word
  - **My words** — save words with ☆; saved words are underlined in your reading; sort newest or A–Z, search, copy the list, delete with undo, and **Review** them as flashcards (Space flips, ← → move)
  - **Data** — [Free Dictionary API](https://dictionaryapi.dev) (Wiktionary, CC BY-SA) and Datamuse for suggestions; needs the internet; lookups are cached
  - US / UK pronunciation first, reading text size, theme, accent, zoom, backup / restore; saved per `?instance=`; two open copies stay in sync
  - **Explains itself** — tips on hover / long-press, one-time notes the first time you open it, read or save a word, and **? How it works** in Settings

- `widget-read-aloud.html` — Reads your text aloud and **highlights each word** as it's spoken (purple accent). Features:
  - **Paste and play** — notes, an essay, a chapter; ▶ / ⏸, previous / next sentence, and **click any word to read from there**
  - **Highlighting** — the word being spoken plus its sentence, or just the sentence; the page follows along as it reads (can be turned off)
  - **Voices** — every voice your device has, grouped by language, with "Try this voice"; speed 0.5× – 2×
  - **Remembers your place** — pause, come back later (even after a reload) and carry on from the same sentence, or start again from the top
  - Uses the device's own speech (Web Speech API): free, works offline with the built-in voices, nothing is uploaded; text size, theme, accent, zoom; saved per `?instance=`
  - **Explains itself** — tips on every button, one-time notes, and **? How it works** in Settings (including why voices differ between devices)

- `widget-equation.html` — Chemical **equation balancer** (green accent). Works fully offline. Features:
  - **Balances anything** — type `Fe + O2 = Fe2O3` (or use →); brackets, hydrates (CuSO4·5H2O), **ions** (Fe^3+, MnO4-, Cr2O7{2-}) and electrons (e-) are understood; even large redox equations with more than one possible answer get the simplest whole-number one
  - **Shows its work** — the balanced equation with proper subscripts and charges, and an atom count for each element (plus charge) on both sides, so you can see it really balances; Copy gives Unicode text (H₂O, Fe³⁺) that pastes cleanly into Notion
  - **Molar masses** of every substance, using the same masses as the Periodic Table widget
  - **Amounts** — enter grams or moles of the reactants for the moles and grams of everything else, the **limiting reactant** and what's left over
  - Clear messages for typos (unknown elements, unclosed brackets, equations that can't be balanced); recent equations; decimal places; theme, accent, zoom; saved per `?instance=`
  - **Explains itself** — tips on hover / long-press, one-time notes, and **? How it works** in Settings on balancing, ions and the stoichiometry

- `widget-python.html` — **Python** that runs in your Notion page (yellow accent). Real Python 3 (Pyodide, downloaded once on first use — about 10 seconds — then cached by the browser). Features:
  - **Editor** — syntax colours, line numbers, auto-indent, Tab / Shift + Tab, Ctrl + / to comment, brackets and quotes close themselves; **Ctrl + Enter** runs
  - **Output** streams as it prints; **input()** works — answers go in the Input box (one per line), which appears by itself when your code asks for input
  - **Friendly errors** — the line is marked in the editor, Pyodide's internal lines are hidden and a plain-English hint explains common mistakes (NameError, IndentationError, missing modules…), with "Go to line"
  - **Stop** a program that runs forever; **matplotlib** charts appear in the output (downloaded the first time you import it); numpy and other Pyodide packages load from your imports
  - **Programs** — several programs saved by name, rename, delete with undo; 7 examples (loops, input, functions, FizzBuzz, a quadratic solver, a guessing game, a chart)
  - Runs in a background worker so the page never freezes; code size, when to get Python ready (on open or on first Run), theme, accent, zoom, backup / restore; saved per `?instance=`
  - **Explains itself** — tips, one-time notes and **? How it works** in Settings

---

## 💼 Business widgets

Widgets for any business Notion template (freelancers, shops, agencies, small teams). Same Notion-native look, Auto / Dark / Light theme, accent colour, zoom, **? How it works** guide, tips on hover / long-press, backup / restore and `?instance=name` for separate copies. Everything is saved on the device; nothing is sent anywhere except the lookups named below.

### 🔗 Links

| Widget | Link |
|--------|------|
| 🧾 Invoice Maker | https://adrisol-studio.github.io/notion-widgets/business/widget-invoice.html |
| ⏱ Billable Hours | https://adrisol-studio.github.io/notion-widgets/business/widget-hours.html |
| ▦ QR Code Maker | https://adrisol-studio.github.io/notion-widgets/business/widget-qr.html |
| ％ GST / VAT Calculator | https://adrisol-studio.github.io/notion-widgets/business/widget-gst.html |
| 🏷 Pricing & Profit | https://adrisol-studio.github.io/notion-widgets/business/widget-pricing.html |
| 🎯 Sales Goal Tracker | https://adrisol-studio.github.io/notion-widgets/business/widget-sales.html |
| 🏠 Loan & Investment Calculator | https://adrisol-studio.github.io/notion-widgets/business/widget-loan.html |
| 💱 Currency Converter | https://adrisol-studio.github.io/notion-widgets/business/widget-fx.html |

### 📐 Recommended embed sizes

| Widget | Mode | Width | Height |
|--------|------|-------|--------|
| Invoice Maker | Editor + preview | 900px | 720px |
| Invoice Maker | Narrow | 380px | 700px |
| Billable Hours | Full | 560px | 640px |
| Billable Hours | Narrow | 360px | 600px |
| QR Code Maker | Wide (form + code side by side) | 820px | 620px |
| QR Code Maker | Narrow | 380px | 700px |
| GST / VAT Calculator | Wide (with the bill) | 860px | 620px |
| GST / VAT Calculator | Narrow | 380px | 680px |
| Pricing & Profit | Wide | 900px | 720px |
| Pricing & Profit | Narrow | 380px | 720px |
| Sales Goal Tracker | Wide | 880px | 640px |
| Sales Goal Tracker | Narrow | 380px | 720px |
| Loan & Investment | Wide | 900px | 700px |
| Loan & Investment | Narrow | 380px | 720px |
| Currency Converter | Wide | 760px | 520px |
| Currency Converter | Narrow | 360px | 640px |

### 📁 Files

- `business/widget-invoice.html` — Invoice maker (indigo accent). Features:
  - **Your business** once (name, address, tax ID, logo, payment details, notes, signature) and **saved clients** to pick from
  - **Line items** with HSN / SAC, quantity, rate and tax; a discount (% or amount, shared across lines before tax), shipping and an optional **round-off**
  - **Tax modes** — India GST within a state (CGST + SGST, each rounded like a real GST invoice) or between states (IGST), VAT / sales tax with your own name, or no tax; tax summed **per rate**
  - **Any currency** (Indian 1,00,000 grouping for INR) with the **amount in words** (lakh / crore for INR)
  - **Numbering** with your own prefix (e.g. ADR/26/041), issue date, payment terms or a custom due date
  - **A4 preview** and **Print / PDF** (only the invoice prints); **Open full page** for a clean printable tab
  - **Invoices list** — draft / sent / paid, overdue shown automatically, filters, totals outstanding / overdue / paid this month; duplicate, delete with undo
  - **From Billable Hours** — hours sent from the hours widget arrive as ready-made lines
- `business/widget-hours.html` — Billable hours timer (teal accent). Features:
  - **One-tap timer** with what you're working on and the client; keeps running across reloads; switch tasks without losing time
  - **Clients** with an hourly rate, currency and colour
  - **Add time by hand** — “1:30”, “1.5”, “90m”, “1h 15m”
  - **Report** — this / last week or month or custom dates, by client, billable vs not, optional **rounding** of each entry (6 / 15 / 30 min) — the report, CSV and invoice always agree to the cent
  - **Send to invoice** — turns unbilled time into invoice lines in the Invoice Maker and marks it invoiced; **CSV export**
- `business/widget-qr.html` — QR code maker (graphite accent). Works fully offline — the QR encoder is built in (ISO/IEC 18004: versions 1–40, error correction L / M / Q / H, UTF-8, best of the 8 masks; checked against the standard's tables and an independent decoder). Features:
  - **Nine kinds of code** — link, text, **Wi-Fi** (guests join without typing the password), **contact card** (vCard), **UPI payment** (any UPI app; optional amount and note), **WhatsApp chat**, email, phone call, SMS — each with checks (UPI ID format, country code, WPA password length…)
  - **Style** — code and background colours (warns when they won't scan), square / rounded / dots, quiet margin, error correction, **your logo in the middle** (switches to Max correction and keeps the logo clear of the code's key parts)
  - **Download PNG** (512–2048 px) or **SVG**, **copy the image**, and a print-size hint for dense codes
  - **Saved codes** library with thumbnails — tap one to edit or download it again
- `business/widget-gst.html` — GST / VAT calculator (green accent). Features:
  - **Add tax** to a price or **remove tax** from a tax-inclusive price
  - **India GST** with the CGST + SGST / IGST split and the current slabs (0, 0.25, 3, 5, 18, 40 %); VAT / GST presets for 20+ countries and any custom rate
  - Type **sums** (1200 + 350, 3 × 499, 2000 − 10%) and decimal commas; the **amount in words**; the total at every other rate
  - **Bill** — lines at different rates with a **tax-by-rate summary**; copy it as a table; optional **round-off**
  - **Recent** calculations
- `business/widget-pricing.html` — Pricing & profit calculator (amber accent). Features:
  - **Cost of one item** (any number of lines), **fees on each sale** (a % and / or a fixed amount — card, gateway, marketplace) and **tax in the price**
  - Price from a target **margin**, **markup** or **profit per item** — or check **your own price**; round up to whole / ending in 9 / .99
  - **Where the money goes** bar (cost · fees · tax · profit), margin and markup, a **discount table** (profit at 5–30 % off and how many more sales make up for it), **break-even** sales a month and a monthly **profit goal**
  - **Products** list to compare side by side; duplicate to try variations; sticky price bar on phones
- `business/widget-sales.html` — Sales goal tracker (green accent). Features:
  - **Goals** in money or a count (sales, clients, units) for a week, month, quarter, year (calendar or **financial year**, e.g. April) or set dates; goals repeat, so past periods stay in the history
  - **Log a sale** in a second (sums work; minus for refunds; back-date it)
  - **Progress** with the even-pace marker, **ahead / behind pace**, where you'll finish **at this rate**, what's **needed a day**, and a cumulative chart against the target line
  - **Recent periods** (hit / missed), edit or delete entries with undo, **CSV export**
- `business/widget-loan.html` — Loan / EMI & investment calculator (blue accent). Features:
  - **Loan** — EMI, total interest, a year-by-year and month-by-month **repayment schedule** with dates, **prepayments** (extra every month and / or a lump sum; shorter loan or lower EMI) with the interest and time saved, and the **real yearly cost with a processing fee**; CSV export
  - **SIP** — monthly investing with a yearly **step-up**, or the monthly amount needed to **reach a target**; **Lump sum** with yearly / quarterly / monthly compounding; both with **today's-money** value after inflation and a growth chart
  - **Saved scenarios** to compare loan offers; any currency
  - Checked against standard results (e.g. ₹25 lakh at 8.5 % for 20 years → EMI ₹21,696); estimates only, not financial advice
- `business/widget-fx.html` — Currency converter (teal accent). Features:
  - **160+ currencies** with daily rates from [ExchangeRate-API](https://www.exchangerate-api.com) (open access, credited in the widget); falls back to European Central Bank rates via [Frankfurter](https://frankfurter.dev); rates are cached, so it **works offline** and says how old they are
  - Convert, **swap**, type sums; **pinned currencies** show the amount in all of them; a **bank / card fee** % shows what you'd really get
  - **Trend** chart (1 month / 6 months / 1 year) for about 30 major currencies; **recent** conversions; copy the result
