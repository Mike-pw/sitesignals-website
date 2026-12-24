# About this site

Notes for the next agent. What the site is for, anything the owner asked for that isn't obvious from the pages, and any interactive part with its tag and the page it is on. Keep it short. Rules that hold for every Carapace site are in `AGENTS.md`, not here.

## What it is

The website for [sitesignals](https://github.com/Performant-Web/sitesignals), an open-source MCP server that lets an AI agent read a site's Google data. It will replace the hand-built site at sitesignals.app. The owner is Mike (Performant). No scripts, no forms, nothing interactive.

## Where the words come from

- **The plan:** [sitesignals#19](https://github.com/Performant-Web/sitesignals/issues/19).
- **The copy:** `docs/site/*.md` in the sitesignals repo, one file per page. Home, Get started, Connect, Security and FAQ were carried over from it.
- **Product facts:** the sitesignals `README.md`. Where the copy and the README disagreed, the README won: the command is `npx -y sitesignals` (it is on npm), the Gmail question is on (the `postmaster` module), and `GOOGLE_API_KEY` is only for Chrome's real-user data.
- **Capabilities** (`content/capabilities.mdoc`) is a snapshot, made from the README's Modules section and the tools' own fields at sitesignals 0.2.0. It does not update itself. After a tool changes, make it again; don't edit it by hand.
- **Google's docs** (`content/google-docs.mdoc`): every link was opened on 2026-12-24. Open any new one before adding it.

## Design

Colours are the old site's (`site/static/style.css` in the sitesignals repo), set in `src/styles/custom.css`. Headings use the system typeface.

## Still open

- The Geist typeface, the favicon and the share image (`card.png`) from the old site are not here yet: they would go in folders Carapace's updates replace, and Mike has not said yes.
- Not built, because Carapace has no place for them yet: structured data, a sitemap, `llms.txt`, plain-text Capabilities, a share image tag, and the changelog (it waits for the first GitHub release).
- The link to Google's email sender guidelines (`support.google.com/a/answer/81126`, on Capabilities) could not be confirmed when checked.
- sitesignals.app still points at the old site. Moving the domain is Mike's.
