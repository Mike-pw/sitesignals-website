# About this site

Notes for the next agent. What the site is for, anything the owner asked for that isn't obvious from the pages, and any interactive part with its tag and the page it is on. Keep it short. Rules that hold for every Carapace site are in `AGENTS.md`, not here.

## What it is

The website for [sitesignals](https://github.com/Performant-Web/sitesignals), an open-source MCP server that lets an AI agent read a site's Google data. It is served at sitesignals.app, where it replaced the hand-built site on 2026-12-24. The owner is Mike (Performant). No scripts, no forms, nothing interactive.

## Where the words come from

- **The plan:** [sitesignals#19](https://github.com/Performant-Web/sitesignals/issues/19).
- **The copy:** `docs/site/*.md` in the sitesignals repo, one file per page. Home, Get started, Connect, Security and FAQ were carried over from it.
- **Product facts:** the sitesignals `README.md`, last read at version 0.3.0. Where the copy and the README disagree, the README wins.
- **Capabilities** (`content/capabilities.mdoc`) is a snapshot, made from the README's Modules section and the tools' own fields at sitesignals 0.3.0 (the npm package and the repo matched). It does not update itself, and the script that made it is not in this repo (Carapace has no site-owned place for one): it read `README.md` and `dist/core` from a checkout of sitesignals, turned the README's tables into table blocks, and wrote the "On this page" list and each "Jump to a tool" line from the headings. After a tool changes, make the page again the same way; don't edit it by hand.
- **Long pages** (Capabilities, Get started) open with an "On this page" list of links to their headings, inside an `aside` block. `custom.css` turns that aside into a sticky list in the right margin on a wide screen, and marks the part being read where the browser can (CSS only, no script). Add a heading there, add it to the list.
- **Google's docs** (`content/google-docs.mdoc`): every link was opened on 2026-12-24, except the email sender guidelines, which Google does not serve to automated fetches; Mike read that page himself. Open any new link before adding it.

## Claims to keep accurate (from Mike, 2026-12-24)

- The DNS record is needed even for a site already in Search Console. One record covers Search Console and Gmail Postmaster Tools.
- Never promise "everything in one terminal". `sitesignals deploy` is untested in Cloud Shell and has not had a real run on a person's own computer; Get started says so.
- Gmail data needs a steady volume of mail. Real-user speed data needs traffic and the optional API key; Lighthouse works for any page.
- No Merchant Center, no e-commerce. No "published with provenance" claim: the package was published by hand.
- Sign-in is GitHub only, one person per deployment.
- Linking to the GitHub repo and the npm package is fine.

## Design

Colours are the old site's (`site/static/style.css` in the sitesignals repo), set in `src/styles/custom.css`. Headings use the system typeface. The text column is 48rem wide (Carapace's is 44rem): Mike asked for slightly wider, and no more, so prose lines stay readable. The gap at the top of a band and the sideways scroll of a table on a phone are Carapace's own since 0.1.4, and this site's patches for them were removed. One table guard stays in `custom.css`: 0.1.4 lets code in any cell break anywhere, which squeezed the first column's names to a few letters, so names keep their words whole here. Remove the guard once Carapace fixes that, and look at the tables at more than one window width when you do.

## The frame, the icon and the site's address

- `src/layouts/Site.astro` fills the `brand` slot with the logo: a rising line that ends in the orange dot (Mike's pick, 2026-12-24), styled by `.brand-lockup`, `.brand-mark` and `.brand-dot` in `custom.css`. It is drawn in the page, not loaded as a file, so the line takes the name's colour in light and dark.
- `public/favicon.svg` is the same logo on a dark tile, in place of Carapace's icon. If a Carapace update puts its own icon back, restore this one from git.
- `content/site.json` has `"url": "https://sitesignals.app"`, where the site is served. With it the build writes the sitemap, `robots.txt`, `llms.txt`, the canonical link, the share tags, a share image per page and the structured data. Don't add any of those by hand.

## Still open

- Geist from the old site is not here; it could go in `src/assets/` now.
- Not built: the changelog page (it waits for the first GitHub release).
- Carapace is at 0.1.4 (`.carapace-version`, and its own files were brought up from the starter on 2026-12-24).
