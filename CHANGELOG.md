# Changelog

## 0.1.0 (2026-12-01)

### Features

- usage: a dialog with Claude Code tokens (and dollars at API list prices with ccusage) for 24 hours, 7 days,
  30 days or everything on record: a headline sentence, the token split, bars stacked by project, projects with
  sparklines, models, the biggest sessions, a breakdown by category, project, feature or session, history by day,
  week or month, and a year calendar
- usage: history that outlives Claude Code's 30-day transcripts (days for 60 days, then ISO weeks and months)
- usage: follows the current context of `goto.context`
- usage: categories from your choice, a `[prefix]` in the session title, or an optional, paid categorizer (off by
  default)
- usage: the ledger, a public format for mods to record their own model calls
