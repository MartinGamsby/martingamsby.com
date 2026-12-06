# martingamsby.com

Martin's bilingual (FR/EN) personal site: Astro, GitHub Pages. **Public repo; every push to
`main` deploys.** Never push: Martin does.

Read `NOTES.md` before changing something. `PLAN.md` holds the locked decisions and open
questions: update it when a decision changes.

## Commands
`npm run dev` · `npm run build` · `npm run new-post -- --fr "Titre" --en "Title"` ·
`npm run localize-images` · `npm run fetch-popularity`

## Design rules (do not break)
- Doors are lenses, never silos: one pool of posts tagged by facet, pages only filter, always
  with a "show everything" way out.
- Every page has its twin: `/fr/…` and `/en/…` mirror each other; posts pair by
  `translationKey`.
- Employer work is attributed ("work I did at …"), with a local screenshot in case it goes away.
- The site works without JavaScript.

## Content rules
- Posts are written in **WriterHelper** (sibling repo), never by a Claude skill.
- Never rewrite a migrated post's text. French is Quebec French in Martin's colloquial voice.
- Post images are self-hosted: after adding an `image:`, run
  `node tools/localize-images.mjs --file <post.md>`.
- `aliases:` are printed in the book (guidepour.com, guidance4.com): never rename one. They are
  unique across both languages; a Guide Pour post is tagged `Djosh Sho`.
- Never move `/{lang}/music/licenses` (printed in every game build) or `/{lang}/privacy`
  (linked by the Google consent screen).
- The game is not out: never print a release date. The wishlist button appears only when
  `steamUrl` is set in `src/data/music-game.ts`.
- Internal links go through `url()`, post images through `imageUrl()` (`src/i18n/ui.ts`).
- Email: never write a literal address in this repo. Pages use the obfuscated `.email-link`
  pattern (see `book.astro`), and the CV address never appears.
