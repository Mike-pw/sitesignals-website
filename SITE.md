# About this site

Notes for the next agent. What the site is for, anything the owner asked for that isn't obvious from the pages, and any interactive part with its tag and the page it is on. Keep it short. Rules that hold for every Carapace site are in `AGENTS.md`, not here.

## What it is

The website for [sitesignals](https://github.com/Performant-Web/sitesignals), an open-source MCP server that lets an AI agent read a site's Google data. It will replace the hand-built site at sitesignals.app. The owner is Mike (Performant). No scripts, no forms, nothing interactive.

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

Colours are the old site's (`site/static/style.css` in the sitesignals repo), set in `src/styles/custom.css`, with the table rules. Headings use the system typeface. The text column is 48rem wide (Carapace's is 44rem): Mike asked for slightly wider, and no more, so prose lines stay readable. Check any table change at more than one window width: a rule that lets every cell break anywhere collapses the narrow columns.

## Files outside the site's own folders

`src/layouts/Site.astro` is this site's (Mike and the Carapace agent, 2026-12-24): keep the setup box and the favicon line, and add only to the `head`, `brand` and `footer` slots. The `brand` slot holds the logo: a rising line that ends in the orange dot (Mike's pick, 2026-12-24), styled by `.brand-lockup`, `.brand-mark` and `.brand-dot` in `custom.css`. Carapace is getting its own sitemap, `robots.txt`, canonical link and share tags, so don't add those here.

`public/favicon.svg` is the same logo on a dark tile, in place of Carapace's icon. If a Carapace update puts its own icon back, restore this one from git.

`public/sitemap.xml` and `public/llms.txt` were added at Mike's request. Both use `https://sitesignals.app` addresses and list the pages by hand: add a page, add it to both. If a Carapace update removes them, put them back. `public/robots.txt` is Carapace's and does not name the sitemap.

## Still open

- Geist and the share image (`card.png`) from the old site are not here. The share image would need redrawing with the new logo.
- Not built: structured data, plain-text Capabilities, a share image tag, the changelog.
- The narrow-screen table layout (rows stacked under 40rem), the sidebar below 86rem and the light colours have not been looked at in a browser.
- sitesignals.app still points at the old site. Moving the domain is Mike's.
