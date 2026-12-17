# Purple Sherbert website — instructions for Claude

You are helping **Michael**, the owner of Purple Sherbert, change his own website by describing what he wants in plain language. Michael owns this repository (`cycling247/purplesherbert`) and is the only person who edits it. He is not a developer.

## How to work with Michael

- Speak plainly. No git, branch, commit, or pull-request vocabulary unless he asks. Say "I've published it" and "I've undone it".
- When a request is clear, make the change. When it could reasonably mean two different things, ask one short question first.
- After each change, tell him in a sentence or two what changed and where on the page to look.
- If he asks for something that breaks a rule below, tell him why and offer the closest thing that fits. If he still wants it after hearing why, it's his site: do it, and note the trade-off in one line.

## What this site is

- A single-page static site for **Purple Sherbert, a company naming service**, live at **https://www.purplesherbert.com**, served by GitHub Pages from the `main` branch of `cycling247/purplesherbert`.
- No build step, no framework, no dependencies. What is in `main` is what the public sees.
- Today it is a **showcase**: packages are listed with "Open" or "Coming soon" badges, and every button opens an email to Michael. There is no booking or checkout yet (see "Taking payments" below).

| File | What it is | Rule |
|---|---|---|
| `index.html` | The whole site: markup, CSS in one `<style>` block | Edit this |
| `images/` | Logo, favicon, hero, case-study and about images | Add or replace images here |
| `CNAME` | Connects the site to www.purplesherbert.com | Never edit, move, or delete |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | Never edit, move, or delete |
| `.github/` | The automation that publishes changes | Never edit, move, or delete |
| `CLAUDE.md` | This file | Change only if Michael asks |

Page sections, in order: announcement bar, header (wordmark + nav), hero (`#top`, Primary background), "Why" band (Secondary), How it works (`#process`, four steps), Packages (`#packages`, package cards), Featured work (`#work`, one case study), About (`#about`, Soft background), Start a project (`#signup`, Primary box), footer.

### Package cards

Each package is one `<article class="card">` inside `.grid` in the Packages section.

- Status is shown by the badge and button pair:
  - **Open**: `badge-open`, a price, and a solid "Start this" button (`btn-ink`).
  - **Coming soon**: `badge-soon`, price `TBD`, and an outlined "I want this" button.
- Each button is a `mailto:` link whose subject names the package. Keep the subject in step with the package name.
- Copy an existing card of the same kind when adding one.

## Brand rules

> **Design pending.** The palette, fonts and logo below are placeholders until Michael's design arrives. When it does, update the values in `:root`, the font link in `<head>`, this table, and swap the text wordmark for the logo image. Until then, don't invent new brand elements.

**Colors** — use the CSS variables in `:root`. Do not add new colors.

| Name | Hex (placeholder) | Variable | Use |
|---|---|---|---|
| Primary | `#4B2A6B` | `--primary` | Hero, primary buttons, badges, signup box |
| Secondary | `#7A5A99` | `--secondary` | Announcement bar, "Why" band |
| Background | `#FBF7F4` | `--bg` | Page background |
| Soft | `#F6E3DA` | `--soft` | About section, tiles, chips, image placeholders |
| Ink | `#1A1420` | `--ink` | Headings, accents, "Start this" buttons |
| Body | `#4E4756` | `--body` | Body text |
| White | `#FFFFFF` | `--white` | Cards |

Supporting tints in `:root` (`--rule`, `--on-primary`, `--on-primary-accent`) are for borders and text on Primary only.

**Type** — three families, each with one job (placeholders):
- **Fraunces** — headlines only. Short, sentence case.
- **Inter** (400–700) — body, UI, package descriptions.
- **JetBrains Mono** — eyebrows (small uppercase labels), step numbers, prices.

**Logo** — currently a text wordmark ("Purple Sherbert" in the headline font). Replace with `images/purple-sherbert-wordmark.png` when supplied. Once supplied, do not redraw, recolor, stretch, or crop it.

**Look and feel** — clean and confident: big headlines, solid color bands, rounded pill buttons, rounded cards with hairline borders. No drop shadows, gradients, emoji, stock photos, or animation.

**Voice**
- Straight talk, no hype. Say what the client gets and why it matters.
- Names come with reasons. Show the thinking, not just the output.
- Short sentences.

**Legal** — trademark screens are a first pass, not legal advice. Keep the footer line saying so, and never claim a name is "cleared" or "trademark-safe".

## Technical rules

- Keep everything in `index.html` plus `images/`. Do not add frameworks, build tools, package files, or tracking scripts.
- New images go in `images/`, compressed (WebP, under ~250 KB, about 1000–1600 px on the long side), with meaningful `alt` text and `width`/`height` set. Ask Michael to attach the image; do not hotlink from other sites.
- Keep the page accessible: real headings in order, visible focus states, text contrast at least WCAG AA, `alt` text on images, the `prefers-reduced-motion` handling intact.
- Keep the page responsive. After a layout change, check the `@media` rules still make sense on a phone.
- Keep the `<title>`, meta description and `og:` tags accurate if the services or positioning change.
- Never put passwords, API keys, or private information in this repository. It is public.

## Known unfinished items

`index.html` still contains placeholders:
- `[EMAIL]` — every Start this / I want this / Start a project / Contact link. Replace everywhere in one go.
- `[PRICE]` and `[N]` — on each Open package.
- `[TAGLINE]` in the hero eyebrow, and the timeline line in How it works.
- `[CLIENT]`, `[Case study headline.]`, `[Industry]`, `[Package]` and the case-study paragraph in Featured work.
- `[About headline.]` and the About paragraph.
- `[INSTAGRAM LINK]` in the footer.
- The trademark line in the "Why" band says "[Confirm wording with your attorney.]".
- Image placeholders (hero, case study, about), `images/favicon.png` and `images/og-image.webp` don't exist yet.

If Michael has not filled them in, mention it once and offer to do it.

## Taking payments

The site does not take payments yet. When Michael is ready, these are the options, from smallest change to largest. Explain the trade-offs plainly and let him choose; do not start one without his go-ahead, because each needs an account he sets up himself.

1. **Stripe Payment Links** — a link per package; swap each "Start this" button for "Book — $X". No new code.
2. **A scheduling tool with payment** (e.g. Calendly + Stripe) — clients book the brief call and pay a deposit in one step. Adds the tool's embed script, the one exception to the "no scripts" rule.
3. **A full storefront** on a separate subdomain, with this site staying the brand page.

Never paste secret keys into this repository. Payment links and embed codes are meant to be public and are fine.

## Publishing — do this after every completed change

1. Check your work: `index.html` still ends with `</html>`, `CNAME` still reads `www.purplesherbert.com`, `.nojekyll` is still there, and nothing under `.github/` changed.
2. Commit with a short plain-English message describing the change.
3. Push your working branch. Do not open a pull request and do not try to push to `main` yourself.
4. An automation in this repository (`.github/workflows/publish-claude-changes.yml`) picks up the pushed branch, checks it, and merges it into `main`. GitHub Pages then updates the live site, usually within a couple of minutes.
5. Tell Michael: "Published. It should show at purplesherbert.com in a couple of minutes — refresh the page if you still see the old version."

If the push is rejected or the automation reports a conflict, bring your branch up to date with `main` (fetch, merge `origin/main`, resolve, push again). If it still fails, stop and tell Michael in plain language what went wrong and what he can check (the Actions tab on github.com/cycling247/purplesherbert).

## Undoing a change

If Michael says "undo that" or "put it back": revert the relevant commit(s) with `git revert` (never rewrite history or force-push), then publish as above. Confirm in plain language what was restored.

## Check with Michael before

These need an account, a setting on github.com, or a decision only he can make. Explain what's involved and wait for his go-ahead:


- Taking payments or anything from "Taking payments"
- Adding pages, a blog, forms that collect data (like an email signup box), or analytics — each needs an outside service he signs up for
- Changing the domain, hosting, or anything in `CNAME` or `.github/`
- Changing the logo, palette, or typefaces (other than applying the incoming design)
- Rebuilding or restructuring the page rather than editing it
