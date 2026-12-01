# Corgi · Usage for Herdr

<h3 align="center">Where your Claude Code tokens went: by project, model, session and category, over 24 hours, a month or the whole year, and kept after Claude Code deletes its transcripts.</h3>

<p align="center"><img src="preview.webp" width="88%" alt="The usage dialog: a headline sentence, range tabs, total tokens with their split, daily bars stacked by project and the projects list" /></p>

<p align="center"><sub>Every picture shows invented projects, sessions and numbers: the real app in a test window, fed with made-up transcripts.</sub></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.16+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

A dialog that reads your Claude Code transcripts and tells you, in one sentence and a few calm charts, how many
tokens you used and on what. Tokens are the unit; dollars at API list prices appear next to them when
[ccusage](https://github.com/ryoppippi/ccusage) is installed. Claude Code deletes transcripts after 30 days; this
mod keeps the numbers: days for 60 days, then weeks and months for good. With a context mod (work and personal
accounts, clients) it shows the context you are in.

## Use cases

- **"Where did this week go?"** Open it: the sentence names the total and the project that took most of it.
- **The month's API value of a subscription.** 30 days, and the dollars at list prices on the right.
- **One session ran away.** Biggest sessions lists the ones at or over the range's average, and a session opens to
  its subagents: which agent read the most.
- **What kind of work costs the most.** Breakdown by category: start a session title with `[review]`, `[fix]` or
  `[research]` (Claude Code's `/rename`), or right-click a session to set it.
- **Two accounts.** With a context mod that publishes `goto.context`, the dialog follows the context you are in;
  without one, it shows every Claude config dir it finds.
- **Your own mods' model calls.** Mods that log to the ledger show up as "Mod model calls", one line per feature.

## Features

A tour, top to bottom.

![The last 30 days in one context: total, split, bars by project, projects with sparklines](docs/screenshots/overview.webp)

- **The headline:** "Blue used 283M tokens in the last 30 days ($290 at API list prices), 49% of it on
  acme/bookshelf."
- **Range:** 24 hours (by hour), 7 days and 30 days (by day), or All (by month).
- **Total tokens** with input, output, cache write and cache read, and the dollars when ccusage priced them, "–"
  otherwise.
- **Bars** stacked by project. A project keeps one color on the whole page.
- **Projects:** a sparkline over the range, tokens, dollars and share. A project is the repo's origin remote
  (`owner/repo`), so every clone and worktree of a repo counts as one.

![All contexts over everything on record, by month](docs/screenshots/all.webp)

- **Models:** tokens, dollars and share per model.
- **Biggest sessions:** the sessions at or over the range's average, with project, category and ticket.

![The last 24 hours by hour](docs/screenshots/day.webp)

- **Breakdown:** by category, project, feature (a ticket key in the title or branch) or session. A session opens to
  why it has its category, its folder and context, its token split, and its parts: the main session and each
  subagent, counted exactly from their own transcripts. Right-click a session to set its category.

![Breakdown by category, one session open with its subagents](docs/screenshots/breakdown.webp)

- **History:** days (60), ISO weeks or months, each bar stacked by project; a row opens to its categories.
- **The year:** a calendar of the last twelve months, the busiest day, the active days and the longest streak.

![History by week and the year calendar](docs/screenshots/year.webp)

## Categories

A session's category comes from the first of these that has one:

1. **You:** right-click the session and pick one ("Automatic" drops your choice).
2. **A prefix in its title:** `/rename [fix] Crash on empty list` in Claude Code. The prefix is a category's name or
   one of its aliases, in any case.
3. **The categorizer**, if you turned it on (below).
4. Otherwise "Uncategorized".

The categories and aliases are in `usage.config.json` (see Settings). The defaults: Feature work (`feat`, `feature`,
`ticket`), Bug fixing (`fix`, `bug`), Research (`research`, `learn`, `spike`), Review (`review`, `pr`), Tooling and
ops (`tooling`, `ops`, `infra`, `ci`).

**The categorizer is a paid model call and is off by default.** With `"categorizer": {"enabled": true}`, the
Breakdown heading shows "Categorize N with Claude · paid". Only that click runs it: one `claude -p` call with the
model you set (default `haiku`) per 25 uncategorized sessions, billed to each session's own Claude account. It sends
each session's title, folder name, branch and the first 500 characters of its first prompt (long secret-like
strings masked), and nothing else. Every call is logged to the ledger, so you see what it cost under "Mod model
calls". Its verdicts are kept; it never asks twice about the same session.

## Works with

Usage, [Go to](https://github.com/saefty/herdr-corgi-goto), the [chat bar](https://github.com/saefty/herdr-corgi-chatbar)
and the other Corgi mods are separate; each works alone.

- A **context mod** (Corgi's `accounts`, or your own) that publishes `goto.context` with each context's
  `CLAUDE_CONFIG_DIR` and the `current` one: usage reads every context's transcripts and shows the current one.
- **Any mod with its own model calls** can write them to the ledger (format in
  [PROVIDERS.md](mods/usage/PROVIDERS.md)).

## Requirements

- `python3` on your PATH, standard library only.
- `git`, to find each folder's repo.
- Optional: `ccusage` for dollars at API list prices (`npm install -g ccusage`).
  Without it every dollar figure is "–".
- Optional, paid: `claude` for the categorizer.
- The Herdr app, 0.1.16 or newer. macOS and Linux.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable usage</code>. By hand: copy <code>mods/usage</code> to <code>~/.config/herdr-app/mods/</code>. There are no keys to merge.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Check it</b><br /><sub>Corgi does this for you. By hand: <code>herdr-app check ~/.config/herdr-app/mods/usage</code>.</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Open it</b><br /><sub>"Usage" in the command palette. The first opening reads your transcripts, which can take a minute.</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-usage/tree/main`

The dialog opens with `mod.open {"name": "usage"}`; bind a key to it in `keys.json` if you like. While open it
runs `python3 collect.py` from the mod folder when its data is older than ten minutes, and ↻ runs it at once. It
reads `<config dir>/projects/` of each Claude config dir, runs `git` in the folders your sessions ran in and, when
installed, `ccusage` (offline prices). It makes no network calls of its own. Its data lives in
`~/.config/herdr-app/usage-data/`.

## Settings

Put what you want to change in `~/.config/herdr-app/usage.config.json`. It goes on top of the mod's `config.json`,
so updating the mod keeps it.

```json
{ "categories": { "Feature work": "Building something for a ticket", "Support": "Helping a customer" },
  "aliases": { "feat": "Feature work", "sup": "Support" },
  "categorizer": { "enabled": true, "model": "haiku", "budget": 0.2 } }
```

| Setting | Default | What it does |
|---|---|---|
| `categories` | the five above | name → one line the categorizer reads (replaces the list) |
| `aliases` | see above | title prefix → category (replaces the list) |
| `categorizer.enabled` | `false` | shows the paid "Categorize" button |
| `categorizer.model` | `haiku` | the model it uses |
| `categorizer.budget` | `0.2` | the most one call may spend, in dollars |

## Commands

For keys and scripts: `usage.range:24h|7d|30d|all`, `usage.group:category|project|feature|task`,
`usage.grain:day|week|month`, `usage.section:<name>`, `usage.refresh` and `usage.categorize` (paid, needs the
categorizer on). They reach the dialog while it is open.

## Tests

`python3 .github/scripts/check.py` runs `mods/usage/test_collect.py` (fake transcripts in two temp config dirs, the
history roll-up, the ledger, the category order) and `node --test mods/usage/test_data.mjs`.

## For mod authors

The ledger format and what usage reads: [PROVIDERS.md](mods/usage/PROVIDERS.md). How it is built: [RECIPE.md](RECIPE.md).

## License

MIT
