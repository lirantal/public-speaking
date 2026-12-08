# Public speaking repository guide

## Add a talk or webinar

1. Confirm the event date, title, organizer, and event URL from the official event page. Check `pages/<year>/` for an existing entry before adding one.
2. Copy the front matter from a recent entry of the same type. Use `pages/YYYY/YYYY-MM-DD.md` for a new event. If that date already has another entry, use a descriptive suffix, as in `pages/2026/2026-09-16_agntcon.md`.
3. Set `date`, `name` (the event name), `type`, `title`, `url`, and `language`. Keep `tags: post`. Use `type: webinar` for webinars, and follow existing entries for other event types. Quote YAML titles that contain a colon. Put the registration or event link in `url` and use `recording_url` and `slides_url` for confirmed links to those materials. Leave unknown fields blank and omit location details for online-only events.

See [the December 2026 Snyk webinar](pages/2026/2026-12-08.md) and [the October 2026 AGNTCon talk](pages/2026/2026-10-23.md) for examples.

## Regenerate and verify the README

- `pages/` is the source for the event list. The **Create gigs** workflow runs after pushes to `main` and commits the generated `README.md` and `README.json`. Put event edits in their dated files and persistent README intro edits in `gigsboat.json`.
- To preview the generated files locally, run `npx @gigsboat/cli@1.13.3` from the repository root with Node.js 24. Use the version pinned in the workflow if it has changed.
- After merging, open [Create gigs](https://github.com/lirantal/public-speaking/actions/workflows/15421294) and confirm the push run for the merge commit succeeds. Then open the [README on `main`](README.md), find the entry under its year, and follow the title link to check that it opens the new event file.
- If the row is missing, check the run logs and the event's front matter. The workflow also supports **Run workflow** on `main` when a rerun is needed.
