# CLAUDE.md — study-log

This file provides guidance to Claude Code when working in `study-log/`. The parent folder's `../CLAUDE.md` conventions apply too.

## What this is

`index.html` — 공부 기록장 (study log). One self-contained Korean page (`lang="ko"`), inline `<style>` + `<script>`, no build step, no dependencies except Google Fonts. Open it directly in a browser (`start index.html`).

## Features

- **공부 계획**: plans per date (‹ › to move between days, defaults to today), optional subject + target minutes, checkbox to mark done, progress bar "n/m 완료", "기록" button copies a plan into the record form, × deletes.
- **뽀모도로**: 25-min focus → 5-min break. A finished focus session adds 25 to the 시간(분) field, counts toward "오늘 n회 완료", beeps (WebAudio) and auto-starts the break; a finished break returns to focus and waits. 건너뛰기 switches mode without crediting time. Remaining time shows in the tab title while running.
- **스톱워치**: the original timer, on the second tab. Stopping writes rounded minutes into the form.
- **기록**: entries (date, subject, minutes, memo), grouped by date, filter chips by subject, delete with confirm.
- **통계**: today / last 7 days / streak / total, 7-day bar chart, per-subject totals.
- **테마**: 자동 → 라이트 → 다크 cycle.

## State & persistence

Single state object `S`, saved as JSON to `localStorage['study-log']` (try/catch around every access):

```js
S = {
  entries: [{ id, date:'YYYY-MM-DD', subject, min, memo }],
  plans:   [{ id, date, text, subject, min /*0 = none*/, done }],
  filter: '',            // subject chip
  theme: null|'light'|'dark',
  tab: 'pomo'|'sw',      // timer tab
  timerStart, timerAcc,  // stopwatch (ms)
  pomo: { mode:'focus'|'break', endAt /*ms or null*/, left /*ms when paused*/, count, countDate },
}
```

- Timers store absolute timestamps (`endAt`, `timerStart`), so they survive reloads; `tick()` runs every 500 ms and finishes an expired pomodoro phase.
- `planDate` (the day being viewed) is a module variable, deliberately not persisted.
- `load()` merges defaults ← localStorage ← hot data and normalizes bad/missing fields (non-array lists, unknown pomo mode). When adding a field, add a default to `S`/`newPomo()` and normalize it in `load()`; the hot `snapshot` already copies all of `S`.
- Dates are local `YYYY-MM-DD` strings (`ymd`, `addDays`) — never `toISOString()` (UTC shifts the day in KST).
- All user text goes through `esc()` before `innerHTML`.

## Style conventions

Same as the parent pages: CSS custom properties with `light-dark()`, `:root[data-theme]` overrides, `*{min-width:0}`, `minmax(0,…)` grids, `clamp()` sizing. Graph-paper background, highlighter yellow `--hl` accent, `IBM Plex Sans KR` + `Chivo Mono`. `[hidden]{display:none!important}` is needed because `.timer` sets `display:flex`. Keep the `claude:search` meta description in sync when features or look change.

## Verifying changes

No node/python here. Use headless Chrome:

- Inject a test script into a **copy** of the page (in a temp folder), run
  `chrome --headless=new --user-data-dir=<temp> --virtual-time-budget=4000 --dump-dom file:///…/copy.html`,
  and have the script write PASS/FAIL lines into a `<pre>` that you read from the dumped DOM. Top-level `let`/`const` (`S`, `$`, `tick`, `load`, `POMO`…) are reachable from another classic script; simulate time by editing `S.pomo.endAt` / `S.timerStart` and calling `tick()`; stub `window.confirm`.
- Screenshots: `--screenshot=out.png --window-size=1280,1000`. Headless Chrome won't go below ~500px wide, so for mobile load the page in a 375px `<iframe>` wrapper.
