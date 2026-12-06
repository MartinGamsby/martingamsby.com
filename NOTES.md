# Notes

Only what the code cannot tell.

- `src/data/post-popularity.json` is the source of truth for the home stars. It is refreshed on
  demand (`/popularity` skill, `fetch-popularity`), never by a commit hook or a cron.
- Without `YOUTUBE_API_KEY` (in `.env`), YouTube scraping is incomplete and rate-limited (429).
- Sibling folders `martingamsby.github.io` and `martingamsby.gitbub.io_en` (the typo is real) are
  the old Jekyll blogs, now redirect shells.

## Open (state not verified in 2026-12)
- Re-run `tools/make-redirect-stubs.mjs --target-base https://martingamsby.com` in the two old
  repos; enable "Enforce HTTPS" in Pages; submit the sitemap in Search Console.
- Registrar forwarding of guidepour.com and guidance4.com is Martin's step.
- Deferred: fold WriterHelper into the site as a web app.
