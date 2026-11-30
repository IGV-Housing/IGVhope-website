# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Static site for igvhope.com (self-contained HTML, no bundler, no package.json; the only build step is the FAQ one below). Every page is a single `.html` file with inline `<style>` and `<script>` — CSS/JS are not extracted into shared files, so a change to nav, footer, or design tokens has to be applied to every page individually (there is no single source of truth to edit once).

## Commands

There is no lint or test tooling — this is raw HTML/CSS/JS served as-is, with one build step:

- **FAQ build**: `node scripts/build-faq.mjs` copies the questions in `public/faq/faq.json` into `public/faq/index.html` (the visible list, between the `FAQ-LIST` markers, and the FAQPage JSON-LD in `<head>`, between the `FAQ-SCHEMA` markers), so search engines and AI crawlers that don't run JavaScript can read them. `faq.json` stays the one copy to edit (the platform's Call Desk reads it too); never edit between the markers by hand. `wrangler.jsonc`'s `build.command` runs it on every `wrangler deploy`, so production always matches `faq.json`; run it yourself after editing `faq.json` and commit the result so the repo and local previews match. The page also re-reads `faq.json` in the browser as a fallback.

- **Deploy**: `npx wrangler deploy` (from repo root). Wrangler reads `wrangler.jsonc`, which points `assets.directory` at `./public`.
- **Normal path**: the `igvhope-website` Cloudflare Workers project is Git-connected for auto-deploy on push to `main` — a plain `git push` is usually enough. Only fall back to a manual `wrangler deploy` if a push doesn't show up live (check the Cloudflare dashboard's Deployments tab first to confirm the Git connection is still intact before assuming the code is wrong).
- **Staging / team review**: push to the `staging` branch — Cloudflare Worker Previews builds it automatically and serves it at `https://staging-igvhope-website.igvhousing.workers.dev/`. Nothing else to run. Production is unaffected: `main` runs the Deploy command (`npx wrangler deploy`) while other branches run the Preview command (`npx wrangler preview`), configured under the Worker's Settings → Builds → "Previews Base" tab. Cloudflare adds `X-Robots-Tag: noindex` to preview URLs itself, so staging can't be indexed against the live site even though it serves production's crawler-friendly `robots.txt`. The preview URL is public to anyone holding the link, though — put Cloudflare Access in front of it if that matters. Note logged-in states can't be tested there: the magic-link Worker's CORS allows only `https://www.igvhope.com`.
- **Local preview**: no dev server is configured in this repo; there's no `wrangler dev` setup beyond what the default `wrangler.jsonc` provides. To preview locally, serve `./public` with any static server that resolves `/about` to `/about/index.html` (matching how Cloudflare serves it). Note the nav's logged-in state can't be exercised locally: the magic-link Worker's CORS allows only `https://www.igvhope.com`, so `/session` fails and the nav always renders logged-out.

## Architecture

### Two nav templates, not one

Pages use one of two independently-maintained header/nav implementations — check which one a page uses before copying nav markup from another page:

- **`<nav id="dash-nav">`**: homepage (`public/index.html`), `terms`, `municipality`, `try-again`, `login/choose`, and everything under `homeownership-academy/`. Uses `.nav-right`, `.nav-signup-btn`, `.mobile-nav-link` classes.
- **`<nav class="site-nav">`**: `about`, `faq`, `how-it-works`, `next-steps`, `impact`, and everything under `resources/`. Uses `.nav-links`, `.nav-cta`, and (mostly) bare `<a href="...">` mobile links with no class.
- `login/index.html` has neither — it's a standalone client-side "unlock" gate with its own minimal nav, not a real login system. It is no longer reachable: logging in now happens at `https://my.igvhope.com`, every "Log in" link on the site points there (plain link, no return address), and `public/_redirects` sends `/login`, `/login/` and `/login/*` there too.

Both templates independently duplicate the footer (`<footer id="dash-footer">` with `.sitemap-col` columns) on every single page — same story: no shared partial, so a footer link/order/copy change means editing all ~30 pages. When doing that, watch for two easy mistakes seen before in this repo: (1) some pages' mobile nav panel uses bare `<a href="/x">` links identical in shape to the footer's bare links — a blind find-and-replace across a whole file can hit both and double up content meant for only one; (2) some pages have their own local variation on link order or wording (e.g. `municipality`'s footer lists Resources before About, `resources/index.html`'s own footer link carries `class="current"`) — verify each file's actual match rather than assuming they're byte-identical.

### Third-party integrations (client-side only, no server code in this repo)

- **HubSpot** (portal `342997618`, na3 instance): the `hs-script-loader` tracking snippet sits in `<head>` on most pages. Lead-capture forms POST directly to `api-na3.hsforms.com` from inline JS (see `submitToHubspot()` in `next-steps/index.html` for the fullest example) — there is no server-side form handler or Cloudflare Worker in this repo.
- **Magic-link session auth**: nav login state (avatar/dropdown vs "Log in" link) is checked client-side against `https://magic-link.igvhousing.workers.dev/session` — that Worker lives in a different repo, not this one.
- **Google Analytics (GA4)**: `gtag.js`, measurement ID `G-V63WBYFEY8`, inserted right after `<meta charset="UTF-8">` on every page.
- **Mapbox**: the `pk.eyJ1...` token embedded in a few pages is a public token (safe client-side) — GitHub push protection flags it anyway; that's expected, not a real leak.
- **ElevenLabs**: the `<elevenlabs-convai>` voice widget appears near the end of `<body>` on most pages.
- **Free webinar offer**: slots are chosen after Gate 3 (homepage and `next-steps`) and after Gate 1 from "Keep Me Updated" (homepage, `about`, `faq`, `how-it-works`). The dates (`WEBINAR_DAYS`) and the booking form GUID (`HUBSPOT_WEBINAR_FORM_GUID`) are duplicated inline in all five pages, so a date or form change must be made in each. Slots less than 7 days away are hidden automatically. Add `?webinar=preview` to a page address to see the offer without saving anything.
- **Welcome page (`/welcome`)**: the page a webinar QR code points to. It is `noindex` and deliberately left out of `sitemap.xml`; don't link it from the main nav or footer. Its two calls to action are set in its script: `SABRINA_MEETING_URL` (`https://my.igvhope.com/book`: the platform's booking page for a 15-minute Microsoft Teams call from the free times in Sabrina's own Outlook calendar; opens in a new tab with `?email=` when this browser knows it) and `MYIGVHOPE_JOIN_URL` (`https://my.igvhope.com/api/portal/welcome-join`: the Join box asks the platform, which checks the email's HubSpot contact for a completed Gate 3 and, if so, sends the IGVhope Account Creation email; otherwise the box says to contact support@igvhope.com, to sign in, or to use an existing invitation; the website sends nothing to HubSpot itself). Its QR code (to https://www.igvhope.com/welcome, IGVhope teal on white, high error correction) is in `public/welcome/qr/` as PNG and SVG. Its images and four videos live in `public/welcome/media/` (about 23MB, mostly the videos). The content came from the "IGVhope Welcome Onboarding Page" draft, minus the sections that draft still marks as unconfirmed.
- **igvhope_portal_role**: the forms never send it. HubSpot sets **IGVhope Database** itself for anyone who has filled in the Gate 1 form and has no portal role yet (workflow "IGVhope Gate 1: portal role IGVhope Database"), and the myIGVhope platform sets the rest (Staff, Owners, IGVhope Residents, Rental Residents, Advocates) once someone joins. A form that sent it would overwrite the platform's value.
- **Form safety (HubSpot sends)**: `submitToHubspot()` (inline on every page that has a form) tries twice, retrying a dropped connection or a 5xx/429 once after 1.5 seconds (a 4xx means HubSpot rejected the data, so it does not retry), and if it still fails it shows a "Try again" banner (`showHubspotSaveError`) instead of failing silently. The hidden bot-trap field on the Gate 1/2/3, Next Steps and Municipality forms is named `gx_hp_7f2` (it used to be `website`, which browser autofill filled in, so real people were skipped) and a filled trap field no longer blocks the send: it only logs a console warning, because HubSpot's bot filtering is on. Every site form also carries the class `hs-form-do-not-collect`, so HubSpot's tracking code does not list it as an automatic "Non-HubSpot form" (those showed up as `#gate1-form`, `#qualify-form` and so on). Change the same code on every page: there is no shared file.

### robots.txt / sitemap.xml

`public/robots.txt` explicitly allows both search engines and named AI crawlers (GPTBot, ClaudeBot, Google-Extended, PerplexityBot, CCBot, etc.) — Cloudflare's "AI Crawl Control" feature has previously injected its own conflicting `Disallow` block ahead of this file's rules at the edge; if AI/search visibility ever regresses, check that Cloudflare setting before assuming this file is wrong. `public/sitemap.xml` only lists real content pages — `login`, `login/choose`, and `try-again` are deliberately excluded.

### What's deliberately not in this repo

`igv platform - management` and `igv platform - supply` (Airtable-backed internal dashboards for `management.igvhousing.com` / `supply.igvhousing.com`, a different domain) were excluded during the original import and must not be re-added here — see the "What changed from the raw export" section of `README.md` for why, including a live credential that was found and stripped.

### Course library structure

`homeownership-academy/` has a `starting-course` plus `course-1` through `course-5`, each with its own `index.html` (overview) and `Lessons/index.html` (a single page that renders different lesson content client-side based on a `?lesson=N` query string — there's no per-lesson route).

**Known content bug, not yet fixed**: `course-4/Lessons/index.html` and `course-5/index.html` are byte-identical duplicates of the "Course 4 - Overview" content — this is a pre-existing authoring mistake (confirmed by diffing against the original pre-Git export, not something introduced during the migration into this repo) and predates this repo. Only `course-5/Lessons/index.html` has real, distinct content. Don't treat either file's current content as correct if asked to work on it.
