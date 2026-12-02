# Push to Play

A workout tracker that runs entirely in the browser. One HTML file, no build
step, no server, no sign-in. Open it, and it works — including offline, once
it has been installed.

Live: https://r4in3k-creator.github.io/Push-to-Play/

---

## What it does

**Browse** — 92 exercises from the [ExRx directory](https://exrx.net/Lists/Directory),
sorted into Push (27), Pull (24), Legs (24) and Abs (17). Tap a category to see
its muscle groups; tap a muscle-group chip to narrow to one — triceps without
the chest and shoulders. Search and an equipment filter compose on top of both.
Anything the directory doesn't cover, you add yourself under **+ New exercise**;
your own exercises sit alongside the built-ins everywhere.

The **⋯** beside any exercise's name opens its options. On all 92 built-ins and
your own alike you can attach **notes and setup cues** — "seat 4, pin 7, elbows
tucked" — which then show on the exercise while it's in your workout, and set a
**default number of sets and rest timer** for that exercise specifically, so
heavy squats load at 4×3:00 and curls at 3×0:45 without resetting anything.
**Archive** hides an exercise from the directory without touching a single thing
you've logged, which is how you get rid of the machines your gym doesn't have.
Exercises you added can also be renamed or recategorised, and deleted — the menu
sits at the opposite end of the card from the **+**, and delete is two taps
inside it.

**Workout** — add exercises to the tray, set how many sets, and expand a card
into one row per set with a weight field, a reps field and a completion
checkbox. Each row shows what you did last time as its placeholder, so you are
never guessing. Filling in a set carries the same numbers forward to the next
one. The ellipsis menu handles supersets and rest timers, per exercise.

**Splits** — eleven templates, each editable: swap an exercise, add a day, add
your own. One tap loads a day into the tray.

| Split | Days | Goal |
|---|---|---|
| Push / Pull / Legs | 3–6 | Hypertrophy |
| PPLUL | 5 | Size + strength |
| Upper / Lower | 4 | Balanced |
| Full Body | 3 | General fitness |
| PHUL | 4 | Power + size |
| Arnold Split | 6 | Mass |
| Bro Split | 5 | Mass |
| Batman | 4 | Athletic strength |
| Smolov Jr | 4 (3 weeks) | Peak one lift |
| German Volume Training | 5 | Hypertrophy |
| StrongLifts 5×5 | 3 | Strength |

**Cardio** — strictly cardio, with an interval timer built around the fact that
you cannot look at your phone while you are running. Pick a machine, and the
interval rows take that machine's own dials:

```
Treadmill                          Stairmaster
  Incline 3   Speed 2.5   2:30       Level 4    5:00
  Incline 8   Speed 3.8  15:00       Level 8    2:00
  Incline 10  Speed 4    10:00       Level 9    2:00
  Incline 2   Speed 3.3   2:30       Level 10   1:00
  Incline 15  Speed 2.5   6:00       Level 8    2:00
  Incline 6   Speed 2.5   2:00       Level 12   1:00
                          38:00      Level 6    2:00      15:00
```

Treadmill, stairmaster, indoor bike, rower, elliptical and jump rope are built
in; add your own machine and name its dials whatever the console calls them.
Running a plan beeps and buzzes at every change, shows the next interval's
settings before you get there, and keeps the screen awake. Save a plan as a
preset and it is one tap next time. Pause, skip and stop all work, and a run you
stop early logs what you actually did.

**Calendar** — every finished session lands on a day, dotted by the categories
you trained, cardio included. Pick a day to see exactly what you did — sets and
reps for lifting, interval by interval for cardio.

**Records** — estimated one-rep max per lift, on the Epley formula
(`weight × (1 + reps / 30)`), charted over time. Bench press, deadlift and
squat are there by default; swap in anything from the directory.

**Share** — Settings → Share turns a workout, or every session in a date range,
into a short text code you can paste into WhatsApp or a text message. Whoever
receives it pastes it back into their own copy and the workouts load, sets and
all. No account, no upload, nothing to sign up for.

---

## Where the data lives

In your browser's `localStorage`, under this site's origin. Nothing is sent
anywhere — there is no server to send it to. That has two consequences worth
knowing:

- Clearing site data for this origin erases your history.
- Your phone and your laptop keep separate copies. The share code is how you
  move a workout between them.
- If the device's storage is full or blocked, a banner says so at the top of the
  page. Anything logged while that banner is up is lost on reload — copy the
  session out through Settings → Share before closing the app.

**Export my data** in the avatar menu writes a JSON file holding everything —
profile, settings, history, records, your own exercises and splits, every note
and per-exercise default, and all of your cardio. Paste that file back into
Settings → Import and it offers to restore the lot. It says what it contains and
warns that restoring replaces what is on the device, because it does.

Keys are all prefixed `ptp-`: `ptp-tray`, `ptp-history`, `ptp-prs`,
`ptp-splits`, `ptp-profile`, `ptp-settings`, `ptp-theme`, `ptp-active-split`,
`ptp-custom-ex`, `ptp-custom-splits`, `ptp-cardio-plans`, `ptp-cardio-log`,
`ptp-cardio-machines`, `ptp-ex-prefs`.

---

## Keeping it up to date

Settings → **App version** shows the build you are running and a **Check for
updates** button. The app also checks quietly a few seconds after every launch
that has a signal, so the button is a way to hurry it rather than the only way
an update is ever noticed. When one is found, a banner offers a reload.

The check does not trust a version string: it fetches the published page and
compares it byte for byte against the copy the service worker has cached. That
catches a deploy even if `VERSION` was not bumped. It also calls
`registration.update()`, which is the only way a changed `sw.js` can be picked
up. Pressing reload primes the cache with the copy it already fetched, so the
new version lands even if the connection drops in between.

After a `git push`, GitHub Pages takes up to a minute or so to publish before
the check will see it.

## Installing it as an app

Open the live URL, then:

- **Android / Chrome** — the install prompt appears in the app itself, or use
  ⋮ → *Install app*.
- **iOS / Safari** — Share → *Add to Home Screen*. (Safari has no install
  prompt; the app detects iOS and says so.)

Installed, it opens full-screen with no browser chrome and loads offline.

---

## The files

| File | What it is |
|---|---|
| `index.html` | The whole app — markup, styles and script in one file |
| `manifest.webmanifest` | Name, icons, colours, standalone display |
| `sw.js` | Service worker: network-first for the page, cache-first for assets |
| `icons/` | 192/512 icons, maskable variants, apple-touch-icon |

Interface icons are [Tabler Icons](https://tabler.io/icons) (MIT), outline set —
31 of them, inlined into `index.html` as an `ICONS` map. Not a CDN and not an
icon font: both are one more thing to fail with no signal, and the whole set is
5 KB.

Paths in the manifest and service worker are relative (`./`), so the app works
from a GitHub project page as happily as from a domain root.

---

## Notes for future edits

Things that look like details and are not:

1. **A backup means every key, and a restore is not a share import.** The export
   object has to list each store explicitly, so a new feature that adds one is a
   new line here — miss it and the backup silently omits that data, which you
   only discover when you restore. Routing a backup through the share importer
   is what once reduced a full file to history alone: that path only understands
   sessions.

2. **`x` dismisses, `trash` destroys.** Seventeen `×` buttons once covered
   everything from "remove an interval you just added" to "delete a training day,
   no confirm, no undo", with nothing to tell them apart. Anything that destroys
   saved data now carries `trash`, turns `--danger` on hover, and confirms with a
   count of what goes with it.

3. **Icons are inlined SVG, never a text glyph.** Thirteen Unicode characters
   used to do icon duty. Two of them — U+23F1 STOPWATCH and U+2699 GEAR — are in
   the emoji set and iOS has no monochrome glyph for either, so it drew them from
   Apple Color Emoji: a colour stopwatch inside a monochrome badge. The rest
   simply arrived at whatever weight the device's fallback font used. `×` and `–`
   still appear all over the app and are *correct* there — "80kg × 8",
   "3–6 days/week" — so a blanket find-and-replace would be wrong; only the ones
   inside a control were swapped.

4. **A custom exercise's `uid` is assigned once and never changes.** The id was
   derived from the name slug, which made renaming one quietly destructive:
   every tray item, logged session, personal record and split day points at the
   id. Entries written before the uid existed adopt their current slug as the
   uid, so their ids survive the upgrade. Names are also *copied* into those
   records at the time they were made, so a rename has to walk them —
   `renameEverywhere()` does that.

5. **Per-exercise preferences live apart from `customEx`.** `ptp-ex-prefs` is
   keyed by exercise id and holds notes, default sets and rest, and the archived
   flag. It is separate because it applies to the built-ins too, and because
   nothing in it may ever reach a share code — codes carry catalogue indices and
   names, never preferences. Archived exercises stay in `EX` so history, records
   and split days still resolve; they are filtered at render only.

6. **`BUILTIN_EX_COUNT` is a boundary, not a statistic.** Share codes address
   built-in exercises by their index in `EX`. Anything past that index is a
   user's own exercise and travels by name instead. `mountCustomEx()` truncates
   to that count before re-appending, so indices can never shift. Adding a new
   built-in exercise anywhere but the end of its category's block will
   invalidate every share code already in the wild.

7. **The phone stylesheet must stay last.** Nearly every rule in the
   `@media (max-width: 560px)` block narrows a rule declared further up the
   file, and at equal specificity the later rule wins. A breakpoint written
   above the rule it means to override loses silently — that has bitten this
   file twice (the bottom tab bar's footer clearance, and the mobile `.tiles`
   gap).

8. **`[hidden]` needs `!important` here.** An author `display` rule outranks
   the user-agent `[hidden]` rule, so several flex containers ignored the
   attribute until `[hidden]{ display: none !important; }` was added near the
   top.

9. **`.layout > * { min-width: 0 }` is load-bearing.** A grid track's automatic
   minimum is `min-content`, and a text input's `min-content` is its default
   character width. Two of them per set row pushed the tray 144px off a 390px
   screen before that guard existed.

10. **The `⋯` menu is in the flow, deliberately.** It was an absolutely
   positioned popover and covered the expanded set rows underneath it. Do not
   put it back.

11. **Colours are separated by lightness, not hue.** The four category colours
   (`#c04529` push, `#2c6bb0` pull, `#94670c` legs, `#00846f` abs) were checked
   for every pair under protanopia, deuteranopia and tritanopia — not just
   adjacent pairs, which is what let an earlier palette ship with push-red and
   legs-gold at ΔE 2.7 under deuteranopia. Each accent also carries its own
   `--on-*` ink token so text on a filled control clears 4.5:1.

12. **Inputs are 16px on phones.** Anything smaller makes Safari zoom the page
   on focus, which on the workout screen means every reps and weight box.

13. **Safe-area insets go through `--sa-t/-r/-b/-l`, not raw `env()`.**
   `env()` cannot be set from script, so raw calls are untestable. The four
   variables on `:root` default to the `env()` values and let a test inject a
   real iPhone's insets. The rules that consume them live in the *last* block
   of the stylesheet, because the phone block above sets `header{ padding: ... }`
   as a shorthand — which is exactly how the landscape inset got wiped once.

14. **The iOS status bar is `default`, deliberately.** `black-translucent` hands
   the strip under the status bar and Dynamic Island to the page and forces
   white status text, which is unreadable over the light theme. With `default`,
   iOS reserves and paints that strip itself and picks its own contrast. The
   top inset is therefore 0 in portrait; the `max()` in the header padding
   means the layout is still correct if that ever changes. The side insets do
   real work in landscape, where the island and the rounded corners are on the
   left and right.

15. **`<meta name="ptp-version">` and `VERSION` in `sw.js` must stay in step.**
    The meta is what Settings displays and what the update check names in
    "version X is available". The comparison itself is a byte compare and does
    not depend on it, so a mismatch degrades the message, not the mechanism.

16. **Bump `VERSION` in `sw.js` on every change.** Installed copies serve from
    the old cache until the version string changes.

17. **The service worker only caches a response that proves it is this page.**
    A captive portal answers a same-origin GET with 200 and its own sign-in HTML,
    which status and type cannot tell apart from a deploy — and caching it
    replaces the offline app with the portal, permanently. The page carries a
    `<meta name="ptp-app">` sentinel and the worker checks for it before writing
    the shell. Do not remove that meta tag.

18. **`load()` takes a shape validator, and every call site passes one.**
    `JSON.parse` succeeding says nothing about shape. One wrong-typed value used
    to throw during init, before any listener was attached — so the tabs went
    dead and Settings → Reset, the only in-app way out, was unreachable. Init is
    also stepped, so one broken panel costs that panel and nothing else.

19. **Cardio is deliberately not a fifth entry in `CAT_ORDER`.** That constant
    drives the exercise tiles, the muscle-group chips and the share codec's
    catalogue indices; adding to it would shift every share code ever written.
    Cardio is a calendar category only — it has its own store, its own data
    shape (intervals with machine dials, not sets with weight and reps), and it
    appears in `CAT_LABEL` so the calendar can name it.

20. **The interval timer runs on wall-clock timestamps.** Decrementing a counter
    per tick drifts over a 40-minute plan, and a backgrounded tab throttles the
    ticks to nothing — with timestamps, returning to the app shows the right
    time rather than however many callbacks fired. Overshoot at an interval
    boundary is carried into the next one rather than discarded.

21. **Category colours are two sets, not one.** The saturated hues are for a
    filled surface with white ink on it. `--push-ink` and friends are the same
    hues re-searched in OKLCH for 4.5:1 as *text*; deriving them by lifting
    luminance alone walks push-red and legs-gold back together under
    deuteranopia. Calendar dots carry category by colour alone, so they also
    carry a shape — circle, square, diamond, bar, triangle.

22. **A logged session is editable in place; the tray is what moves it.** The
    calendar's day detail owns everything that happens *on* that day — the sets
    inside an exercise, the order of the exercises, the order of a cardio
    session's intervals, and the day's own date. Nothing there routes through
    the tray, because a round trip would mean the day briefly does not exist.

23. **Nothing may copy a logged session into the tray while leaving it in
    history.** That is what "Load into workout tray" used to do, and because
    logging merges same-day entries by appending `setLog`, re-logging it doubled
    every set. The two safe shapes are the only two offered: *Add exercises to
    this day* copies nothing and only aims the tray's date, and *Repeat this
    workout today* copies but lands on a different date — so it is hidden on
    today's own day, where it would merge back into its own source.

24. **`trayDate` is a one-trip instruction, and it is cleared by the log that
    consumes it.** It also expires: a stored date already in the past when the
    app reopens is dropped at boot, because silently filing today's session
    under last Tuesday is worse than forgetting which day was meant. While it is
    set it must be *visible* — the banner sits above the mode switch, not inside
    the tray, since on a phone the tray is a mode you have to be in and the
    whole point is knowing the target while browsing for what to add.

25. **Re-dating a day is a merge, not a move.** The target date may already hold
    work. It uses the same rule as logging — same exercise twice in a day
    appends its sets — because that is what a two-a-day is. Lifting and cardio
    on the same date move together.

26. **Every cardio entry carries a `cid`.** The store is one flat array across
    all dates, so position was the only handle on a row and reordering or
    re-dating made position a lie. Old entries are assigned one on first read
    and written straight back — an id regenerated each boot is not an id.

27. **`.btn-danger` is coloured at rest, not only on hover.** A phone has no
    hover, so every destructive button looked exactly like the harmless one
    beside it right up until it fired.

28. **"Reset all data" clears every key in `KEY`** — it iterates the object
    rather than listing names, plus the two `-draft`/`-m` suffixes, and spares
    only the theme. The hand-written list it replaced stopped at the nine stores
    that existed when it was written, so a reset left the cardio log and every
    exercise note in place while telling the user the opposite. Same rule as
    the backup: anything added to `KEY` is covered automatically.

29. **The catalogue is append-only, and that is load-bearing.** `EX.forEach((e,i)=>
    e.id = e.cat + "-" + i)` makes an exercise's id its position, and the share
    codec addresses built-ins by that same position (`EX_INDEX`). Inserting one
    entry ahead of another silently rewrites every code ever shared and orphans
    every logged set that referenced the shifted ids. New exercises go at the
    END of the array, always. The 92 original entries keep their order *and*
    their names — the split templates reference them by name.

30. **Two source directories, so nothing may hard-code one.** The first 92
    entries come from ExRx.net and the 325 after them from StrengthLog. The card's
    source link reads its label from the URL's own hostname (`sourceName()`); it
    used to print "exrx.net" under every built-in, which became untrue the moment
    a StrengthLog row rendered. Both are credited in the footer.

31. **Muscle-group chips and the equipment filter are derived from `EX`, never
    listed.** Adding Forearms & Grip and Neck under Pull, and Kettlebell, Band,
    Smith Machine, Plate, Sled and Medicine Ball as equipment, needed no change to
    either control. `CAT_SUB` is the one place a group list is written out by hand,
    so it is the one place to remember.

32. **Where the two directories describe the same movement with the same
    equipment, the StrengthLog row is dropped and the app's own name stands** (69
    of them). Where the match is only approximate — a different grip, a different
    bar, weighted versus not — BOTH are kept. A near-duplicate costs one row in a
    searchable list; a wrong merge costs an exercise the user went looking for and
    could not find.

33. **44px is the floor for anything pressed during a set.** The tick on a set row
    was 20px, then 28px after a first attempt, against a thumb that lands on about
    44. The visible box still draws at 24px and the rest is padding, so the target
    grows without the row getting heavier. Same for the icon buttons (40px) and the
    weight/reps inputs.

34. **Log and Clear are never adjacent, never the same size, never the same
    colour.** They sat one under the other with an 8px gap, so a thumb aiming for
    the button pressed every session landed on the one that throws the session
    away. Log is a filled 52px primary; Clear is a 44px outline in danger red
    below a rule, and asks first — naming how many completed sets would be lost.
    Remove-from-workout left the item row for the same reason and now lives at the
    bottom of the item menu.

35. **The rest timer runs on the wall clock, like the cardio one.** It used to
    subtract one per `setInterval` tick, which a backgrounded phone throttles to
    roughly a tick a minute — so a 90-second rest counted to about 88 and stalled.
    It now reads an end timestamp, and `visibilitychange` reconciles on return
    rather than trusting whatever the last tick left behind.

36. **Background sound needs all three of: a running timer, unlocked audio, and a
    media element.** A silent one-second loop plays for the length of a rest —
    that is what keeps JS timers at full rate and the audio session open, and it is
    why the loop stops the moment the last timer does (it costs battery). The tone
    is primed on the tap that starts the rest, because "the timer finished" is not
    a user gesture. And it is an `<audio>` element, not Web Audio: an AudioContext
    is suspended in the background and a note scheduled for the future never fires.
    Both WAVs are generated at runtime — a binary blob would cost more than the
    twenty lines that build one. If the OS evicts the app, nothing sounds; the
    notification is the second chance, and no serverless web app can do better.

37. **Tray order is the session's order.** Up / Down / Do next live in the item
    menu rather than the item row, which is already the most crowded strip in the
    app and the subject of invariant 34. The menu deliberately stays open on the
    moved item so a second tap moves it again.

38. **Nothing is in a box that does not need to be.** Every exercise used to be a
    filled, bordered card with a 3px coloured left edge; nine stacked read as nine
    competing objects. They are rows on one sheet now, divided by hairlines —
    `.tray-item`, `.card` and `.sess-ex` all lost their fill, border and radius and
    gained a `border-bottom`. This is the single change that makes the app feel
    calm, and the one to defend if a future edit wants to put the boxes back.

39. **The category colour is a dot, drawn by a pseudo-element.** The five hex
    values are untouched — invariant 21 still governs them — but they went from
    3px borders and tinted surfaces to an 8px disc on the name, roughly a tenth of
    the area. The dot is `::before` on `.ex-name` / `.card .name` / `.sess-ex .nm`
    precisely so no markup or script had to change for it, and it is absolutely
    positioned with `padding-left` on the name rather than sitting inline: inline
    it stole 17px from an already-tight column and pushed every long exercise name
    onto a second line.

40. **Warm greys, not blue-grey.** The old slate was cool (`#131519`); the stack is
    now warm paper `#f7f5f2` through warm charcoal `#14120f`. Same token names,
    same structure, same three-state theme machinery — only the values moved, which
    is why the swap was safe. Every text token still clears 4.5:1 on every surface
    it lands on, verified in-browser rather than on paper.

41. **Two typefaces, not three.** Oswald and JetBrains Mono are gone. Inter with
    `font-variant-numeric: tabular-nums` lines a set column up exactly as a
    monospace did, and a serif (Source Serif 4) appears only where a number is the
    point — the stat tiles and the PR hero. Headings are sentence case: a condensed
    uppercase heading shouts, and in this system size and whitespace carry the
    hierarchy. **Name concrete families before the generics in the fallback stack** —
    `ui-sans-serif` resolves to a *serif* on some Linux fontconfig setups, which is
    how a sans-serif rule renders with serifs.

42. **One filled button in view at a time.** `.log` is the only solid control on
    the Train screen; everything else is an outline or text pill at `999px`. This
    is also the furthest Clear has ever been from Log, which is invariant 34's
    problem solved a second way.

43. **Progression rules suggest; they never decide.** Linear, double progression
    and Greyskull LP are a per-exercise preference (`prog`, `progInc`, `progLo`,
    `progHi` in `ptp-ex-prefs` — no new storage key, so backup and reset already
    cover them). A rule fills placeholders and offers one tap to accept. It only
    fills sets that are blank and unticked — a number you typed is a decision and
    a suggestion does not overrule it — and a missed session simply produces the
    same suggestion again. Nothing turns red.

44. **The progression engine is a pure block between `/*<progression>*/`
    markers.** `tests/progression.test.js` lifts that block out of `index.html`
    and runs it directly, so the code under test is the code that ships. Keep it
    free of DOM, storage and `unit()` so that stays true. The working weight is
    the heaviest logged, so warm-up sets can neither pass nor fail a rule.

45. **The idea came from openGym; none of the code did.** That project is
    AGPL-3.0 and this one is not, and its exercise media is licensed for openGym
    only. The three rules were written from the published descriptions of the
    programmes. Do not paste from it.

46. **The next-target pill replaces the equipment badge; it does not join it.**
    Three badges do not fit beside the row's controls at 390px, and a wrapped
    pill costs a whole row on every exercise — there is a test asserting the
    suggestion adds no height. It also drops the unit for the same reason: the
    column beneath already says kg or lb.

47. **Only what changed moves.** The tray, directory and calendar rebuild their
    markup on every interaction, so an animation on an always-present class
    replays across the whole list each time a set is ticked. Entrances are keyed
    off the one-shot `fx` flags a handler sets for the single thing about to
    appear; each render spends the flags it used; and a document-level
    `animationend` listener strips `.enter`/`.pop`, because a class left behind
    replays whenever its panel is hidden and shown again.

48. **Never put a filter or transform on `<header>`.** The phone's bottom tab bar
    is a `position: fixed` child of the header, and `backdrop-filter`, `filter`
    and `transform` each make their element the containing block for fixed
    descendants — the tab bar leaves the bottom of the screen and lands on the
    header. The frosted effect therefore lives on `header::before`.

49. **Motion is short, optional and never in the way.** Nothing exceeds about a
    quarter of a second, nothing delays input, and `prefers-reduced-motion`
    collapses every duration. Press feedback is listed per control rather than
    applied to every button, because the floating pills and the toast own their
    own transform.

50. **The rest timer never holds the phone's audio.** iOS treats a page that is
    playing an `<audio>` element as a media app and pauses or ducks your music
    for as long as it plays. So the default alert ("Beep over my music") sets
    `navigator.audioSession.type` to `ambient` at load, switches to `transient`
    only for the two seconds the tone plays, and hands the session back
    (`releaseAudio()`) as soon as no rest or cardio run is going. The silent
    looping track that lets a beep fire with the phone locked is opt-in
    ("Beep when locked"), and is released the moment its rest ends or is
    skipped. Tests spy on `play()` and the session type to hold this.
51. **Rest timers are wall-clock and saved.** Each running rest is stored as its
    end time in `ptp-timers`, so a refresh or a relaunch resumes the countdown
    where it really is; one that ended while the app was closed gets a toast,
    not a late beep.
52. **Sets are logged on the exercise's own page.** The workout list is an
    overview — name, next target, rest, "N of M sets done" — and tapping a row
    opens `#focusPage`, which holds only that exercise: its sets, ticks, Add a
    set / Remove last set, the rest countdown, and Previous / Next to walk the
    workout. It is a history entry, so the back gesture closes it. The page and
    the list draw from the same `tray`; `renderTray()` redraws both. In this
    file `history` is the workout log, so the page uses `window.history`.

53. **Clearing a workout is out of the way and can be undone.** It used to sit
    at the foot of the list, one slip below Log, and wiped workouts by accident.
    It now lives in the workout's ⋯ menu at the top (with Copy as text), leaving
    Log as the only control at the bottom. Clearing shows an Undo toast for
    seven seconds; it only asks first when ticked sets haven't been logged.

54. **Credits live in Settings, not on every screen.** The ExRx / StrengthLog
    attribution and the "not affiliated" line are in Settings → About & credits.
    The only trace at the foot of each page is a small (i) that opens it — keep
    the attribution itself; the sources ask for it.

55. **openGym is a source of ideas, never of code.** It is AGPL-3.0 and its
    exercise media is licensed to openGym alone. Set types, the effort column,
    swipe gestures, the rest flash, screen-awake and the progress charts were
    written here from its feature descriptions. The one third-party asset is
    the body outline in the muscle map: MuscleMap by Melih Colpan, MIT,
    credited in Settings → About & credits. Keep that credit if you keep the map.
56. **A set may carry `k` and `e`, and is otherwise exactly as before.** `k:"w"`
    is a warm-up, `k:"d"` a drop set; `e` is effort (RIR or RPE, per the
    setting). Both are omitted when unused, so old history and share codes read
    unchanged. Warm-ups and drop sets never feed records, the 1RM chart, the
    muscle map or progression rules — `workSets()` is the one filter.
57. **Timed and per-side belong to the exercise.** Name rules (`timedByName`,
    `SIDE_RX`) set the default; the exercise editor overrides with
    `measure: reps|time` and `side: yes|no` (strings, because `setPref` drops
    `false`). A logged item records `timed`/`side` so history keeps its meaning
    if the rule changes later.
58. **The set number is the set's menu; swipe is a shortcut to it.** Swipe right
    copies a set, left deletes it with Undo. Every swipe action is also in the
    menu, for keyboards and anyone who doesn't swipe. The row only takes over a
    drag once it is clearly sideways, so scrolling never deletes anything.
59. **Charts use one ink ramp.** Magnitude in the heatmap and muscle map is the
    app's text colour mixed into the surface in four steps — monotonic in both
    themes (tested), colour-vision safe, and never mistaken for the push / pull
    / legs colours. Every chart has a hover/tap readout and a table view.
60. **The screen flash is opt-in and slow.** Three pulses at under three a
    second, drawn with Web Animations so the global reduced-motion rule can't
    flatten it; reduced motion gets one slow pulse instead.

61. **Favorites is the directory, filtered — not a second list.** A star sets
    `fav:"1"` in that exercise's prefs (`ptp-ex-prefs`), so it travels with
    export and survives renames. The Favorites tab reuses the same tiles,
    muscle-group chips, search and cards through `libPool()`; only the split
    loader and "+ New exercise" are hidden there. Phones get it as the third
    Train tab; desktops, which show the library permanently, get an All /
    Favorites switch. "+ Add" and "Browse exercises" return to whichever of the
    two you used last (`ptp-lib`).

62. **The Train tabs move like one control.** A pill (`.ms-thumb`) slides under
    the selected tab with a slight overshoot; the pane you switch to slides in
    from that tab's side; the first eight cards follow one after another; the
    tab icon pops (the Favorites star twirls) and a count badge bumps when its
    number changes. The smaller switches (`.seg.has-thumb`) get the same pill,
    moved by a MutationObserver on `aria-checked`, so no caller has to know.
    None of it plays on first paint (`booted`) or with reduced motion, and every
    class is one-shot — the `animationend` cleaner removes it.

63. **One exercise can be logged on its own.** "Log this exercise to today" on
    the exercise page writes that exercise into the day's session through the
    same `logToHistory()` as Log session, so exercises logged one at a time
    still make one session for the day. Only ticked sets go in (numbers in an
    unticked set may just be carried forward); if nothing is ticked it asks
    before logging the filled ones. The exercise leaves the workout, the page
    moves on, and Undo restores both the log and the workout exactly.

64. **A ticked set never touches a media element in the default alert mode.**
    Any `<audio>` play() — silent, muted, it doesn't matter, iOS ignores
    `.volume` — makes iOS treat the page as a music player and pause yours.
    "Chime over my music" wakes an AudioContext on the tick (a tap, so it's
    allowed) and synthesises the rest-end chime into it with the audio session
    left at `ambient`, which mixes. Only the opt-in "Beep when locked" mode uses
    media elements. Tests spy on `play()` and on every audio-session change.
65. **Outside the app the rest shows as a notification, not a live countdown.**
    iPhones don't let web apps run Live Activities, and a backgrounded page
    stops running, so on leaving the app mid-rest a silent notification
    (tag `ptp-rest`, via the service worker) says the time left and the clock
    time the rest ends. Where the page keeps running it refreshes every 15 s;
    coming back closes it. In the app the timer is unchanged.
66. **PR = heaviest weight lifted (most reps breaks a tie).** Shown on directory
    cards, the workout row and the exercise page. A ticked set is a New PR if it
    is heavier than ever, or more reps than ever at a weight lifted before.
    Holds compare seconds, bodyweight work compares reps. Warm-ups and drop sets
    never count. `prFor()` caches per exercise; any write to history clears it.
67. **Plate calculator lives in each set's menu.** Barbell and Smith machine:
    (weight − bar) ÷ 2 per side. Plate-loaded machines (Machine, Plate, Sled):
    no bar, the plates make the whole weight — 50 lb is 45 + 5. Dumbbells,
    cables, pin stacks and bodyweight get none. Bar weight and the plates your
    gym has are in Settings; if the plates can't make the weight exactly it
    shows the closest one they can.

68. **Day Colour: the background means something.** `html.dc` (Settings →
    Day colour backgrounds, on by default) paints the page ground: today's
    training day on Workout (the category with the most sets), the category
    being browsed on Browse, graphite everywhere else. `syncGround()` sets
    `--ground` from the `--day-*` tokens, fills the band above the sheet
    (`#dayHero`) and colours the phone's status bar through `theme-color`. On a
    phone the Workout / Browse / Favorites switch moves into the band and back.
    The exercise page takes its exercise's colour, with the rest timer as a
    ring and the sets on a sheet. White on every ground is at least 6:1; all of
    it is scoped to `html.dc`, so switching it off restores the plain look.
69. **Category colours were re-stepped for colour blindness.** The old push red
    and legs gold were nearly identical under deuteranopia. The new four
    (`#9c4535`, `#2e64a6`, `#ab8632`, `#2c9a88`) pass the all-pairs check in
    both themes. Re-run the dataviz validator with `--pairs all` before changing
    any of them.
70. **The bottom bar has its own icons** (`pp-train`, `pp-splits`, `pp-cardio`,
    `pp-calendar`, `pp-records`): one line weight, each drawing its tab's idea.
    The open tab gets a soft pill behind its icon.

### Tests

They live in `tests/` because the earlier suites lived only in a scratch
directory and were lost, twice, when that machine was recycled.

```
node tests/progression.test.js        # the progression maths, no browser
python3 -m http.server 8099           # then, in another terminal:
node tests/app.test.js                # needs `npm i playwright`; seeds from tests/seed-history.js
```

### The share format

```
PTP2~W<u>~<name>~<item>!<item>…                 one workout
PTP2~L<u>~<name>~<YYYYMMDD>~<off>=<items>;…     a training log

<u>     unit the weights are in: "k" kg, "l" lb. Absent on codes written before
        units were carried; those read as kg and are converted on import.
item = <ref><mode><body>[+<letter>]
  ref   base36 index into the built-in catalogue, or "?" + base64url of
        "<name>" or "<name>\u001f<cat>\u001e<equipment>" for your own exercises
  mode  "*" = a plain set count
        ":" = "-"-joined sets, each "80x8" (weight × reps) or a bare rep count
  +A    superset group, scoped to this one message
  off   days after the start date, base36, 0…3650
```

The importer also still reads the older `PTP1` base64 format, so codes shared
before the compact encoding landed keep working.

---

Exercise names, muscle groups and equipment come from two public directories:
[ExRx.net](https://exrx.net/Lists/Directory) (the original 92) and
[StrengthLog](https://www.strengthlog.com/exercise-directory/) (the 325 after
them). Names and classification only — no instructional text was copied. Each
card links back to its own source.
