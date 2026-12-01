# Corgi · Usage

A dialog that shows how many Claude Code tokens were used, on what, and over time: by range, project, model,
session, category, and as a year calendar. It reads Claude Code's transcripts, keeps the numbers after Claude Code
deletes them, and shows the current context of a context mod (`goto.context`).

![Usage](preview.webp)

**What you see:**
- The dialog (`mod.json` overlay: `dialog`, 980 × 760), `popover` background, 13 px text. A header (20 × 12 px
  padding, `border` line under it): "Usage" (15 px semibold), a chip on `raised` with a 7 px dot (the context's
  color, or `muted` for all) and the context's label or "All contexts", then on the right a status line (11 px,
  `dim`; `blocked` only for errors or a context that isn't ok: "as of 10:40", "updating…", "categorizing (paid)…")
  and ↻ ("…" while busy).
- A scrolling body, 20 px side padding, in this order (`SECTIONS` in main.js):
  - headline: one 17 px sentence: "<Label> used 283M tokens in the last 30 days ($290 at API list prices), 49% of it
    on acme/bookshelf." ("You used" without a context, no dollar part when unpriced; "No Claude Code usage in …"
    when empty; "Reading your Claude Code transcripts…" before the first run).
  - range: a segmented control 24 hours / 7 days / 30 days / All (`selected` on `surface`).
  - totals: "Total tokens" with the number at 30 px semibold; Input, Output, Cache write, Cache read in `muted`;
    on the right "API list prices" with the dollars at 20 px, "–" without ccusage.
  - bars: 120 px of columns, one per hour (24 h), day (7 and 30 days) or month (All), stacked by project with the
    largest at the bottom, the range's top 8 projects in their palette color, the rest `dim`; first, middle and
    last label under it.
  - projects: up to 12 rows: an 8 px color square, the name with "N sessions" under it, an 84 × 18 px sparkline
    over the range's buckets, tokens, dollars, share.
  - models: up to 8 rows with a 120 px share bar.
  - sessions: "Biggest sessions" (note: "at or over the range's average"), up to 8, title with project · category ·
    ticket under it.
  - breakdown: Category / Project / Feature / Session, a tree that opens group → session → details (category and
    why, project, folder, context, ticket, token split) and parts (main session, each subagent or ledger feature).
    A paid "Categorize N with Claude · paid" button sits on the heading only when the categorizer is enabled and
    sessions wait.
  - history: Days / Weeks / Months, rows with a 220 × 8 px bar stacked by project; a row opens to its categories.
  - year: "The year", 53 week columns of 11 px squares (Monday on top), `raised` for none, `accent` at 0.3 / 0.5 /
    0.75 / 1 by quartile of the active days; Busiest day, Active days, Longest streak.
- A right-click on a session opens a popup (240 × 300) with the categories and "Automatic".

**How it behaves:**
- On opening, and every 10 minutes while open, it runs `collect.py` when `report.json` is older than 10 minutes or
  the contexts in `goto.context` changed; ↻ runs it at once. It watches `usage-data/` and reloads on every write.
- The filter is `goto.context.current`: rows whose entry `context` differs are left out everywhere, the year too.
- Range, group and grain are kept per mod in `localStorage`.
- Commands (from `nextCommand`): `range:<24h|7d|30d|all>`, `group:<category|project|feature|task>`,
  `grain:<day|week|month>`, `section:<name>` (scrolls to it), `open:<row key>` (opens a tree row; for demos),
  `refresh`, `categorize`.

**Built from:**
- `mods/usage/mod.json`: `{"place": "none", "title": "Usage", "overlay": {"kind": "dialog", "width": 980, "height":
  760}, "palette": [{"title": "Usage", "command": "mod.open", "args": {"name": "usage"}}]}`.
- `main.js`: the view; two roles by `props().recat` (none: the dialog; set: the category popup). Uses `exec`,
  `appHome`, `readTextFile`, `writeTextFile` (with the expected old text), `watchFolder`, `shared`, `openOverlay`,
  `closeOverlay`, `notify`, `nextCommand`, `checking`, `theme`.
- `data.js`: every number on the page, pure functions without `herdr` (`rows`, `total`, `groupBy`, `models`,
  `rangeBuckets`, `historyBuckets`, `year`, `headline`, `contextDirs`), tested by `test_data.mjs`.
- `collect.py [--data DIR] [--contexts JSON] [--categorize]` (python3, standard library). Writes into
  `<app home>/usage-data/`:
  - `files.json`: per transcript, keyed by path and stamped by mtime and size, its responses
    `[key, local hour, model, in, out, cache write, cache read]` and the session's title, folder, branch and first
    prompt (500 characters), or a subagent's name and kind. Unchanged files are not read again.
  - `history.json`: `{v, days: {day: {sid: entry}}, weeks: {"2026-W48": …}, months: {"2026-11": …}, rolled: [days],
    daily: {day: {context: tokens}}, tasks: {sid: {title, context, folder, project, category, category_source,
    category_reason, ticket, feature}}, generated_at}`. An entry is `{context, tokens, in, out, cw, cr, cost|null,
    models: {model: [tokens, cost|null]}, parts?: [{name, kind, tokens, cost, calls?}]}`.
  - `report.json`: `{generated_at, today, priced, contexts: {id: {dir, status}}, categories, categorizer: {enabled,
    model, pending}, recent: {"YYYY-MM-DDTHH": {sid: entry}} (the last 24 hours), errors}`.
  - `project-paths.json` (folder → project key), `overrides.json` (sid → category, written by the popup),
    `verdicts.json` (the categorizer's answers).
  - Exit 0 complete, 2 written with `errors`; one run at a time (`fcntl` lock on `.collect.lock`).
- `ledger.py`: the ledger (`log`, `entries`, `claude`), its format in `mods/usage/PROVIDERS.md`.
- `config.json`: the default categories, aliases and categorizer settings.

**Watch out:**
- `cx.notify()` is not allowed while `render` runs, and `cx.spawn` runs its task up to the first `await` at once:
  start a refresh from `render` with `cx.timer.after(0, …)`.
- A window that is covered or minimized draws no frames, so the stale check in `render` waits for the next frame.
- The same response can sit in two files (a forked or resumed session copies the history). Responses are keyed by
  message id and request id and counted once per context, for the file whose first response is older.
- Only responses with `usage` count; `<synthetic>` responses don't.
- Dollars: `ccusage claude daily --breakdown --offline` once per context and run gives each day's exact cost per
  model; it is shared out over sessions by weighted tokens (output 5×, cache write 1.25×, cache read 0.1×). Without
  ccusage `cost` is `null` and the page shows "–"; a failing ccusage is an error, and the known dollars are kept.
- QuickJS has no `toLocaleString` grouping: format numbers by hand.
- The categorizer spends money: it runs only with `--categorize`, which only the button (or `usage.categorize`)
  passes, and only when enabled in the settings.
- `herdr-app check` renders the dialog with no data; check the popup by hand.

## Behavior to preserve

These must still work after any change. People's history and other mods' ledger lines depend on them.

- A day's number for a session never goes down: a recount that sees less (deleted transcripts) keeps the old entry.
- Days older than 60 days roll into their ISO week (with parts) and calendar month, once each (`rolled`); months
  never come from weeks, and "All" adds days and months, never weeks.
- The history files keep their names, folders and fields; a field is only ever added.
- The ledger format and place (`usage-data/ledger/usage-YYYY-MM.jsonl`, the fields in PROVIDERS.md) stay, and
  unparseable lines are skipped.
- The category order stays: your override, a title prefix, the categorizer, Uncategorized.
- No model is called without the paid button or command, and never when the categorizer is off.
- Tokens show without ccusage; dollars are "–" then, never $0.00 and never an error.
- The filter follows `goto.context.current`; without `goto.context`, every Claude config dir found is shown.
- A project is the origin remote's `owner/repo`, the same for every clone and worktree.
- No network call of its own; ccusage runs `--offline`.
- The dialog still opens with `mod.open {name: "usage"}`.

**Done when:** `python3 .github/scripts/check.py` passes; `herdr-app check mods/usage` passes in a test home;
in a test window with invented transcripts the dialog shows the totals, all four ranges, the breakdown with a
session opened, the history and the year, and the context chip follows `goto.context.current`.
