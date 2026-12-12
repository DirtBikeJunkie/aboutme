# About Me Page: Handoff

## What this is

A one-page portfolio site (`index.html`) for Shariq Wahidi, Cloud Platform & SRE Engineer on Azure. It is written for **hiring managers**: strengths, skill levels with evidence, selected work, and side projects. Printing it gives a two-page résumé.

It is built the way `bjjstrength` is (same owner, sibling folder): one hand-written HTML file, no framework, no build step, served by GitHub Pages at **https://swahidi.dev/** (see "Domain"). It is styled as a retro 8-bit screen: pixel fonts, a dark navy palette with arcade accents, notched pixel boxes and faint scanlines.

The content comes from a review of every commit and pull request GitHub could find for the account, personal and employer repositories alike (see "Refreshing the numbers").

## Files

- `index.html`: the entire site (HTML and inline CSS, no JavaScript), about 440 lines.
- `fonts/`: self-hosted pixel fonts, latin subset from Google Fonts: `press-start-2p-400.woff2` and `vt323-400.woff2`, plus their licences (`OFL-PressStart2P.txt`, `OFL-VT323.txt`). The OFL requires the licence to travel with the font files, so keep them together.
- `icons/icon.svg`: the favicon, a 16×16 pixel-art "SW" monogram.
- `CNAME`: the custom domain for GitHub Pages (see "Domain"). Don't delete it.
- `bjj/index.html`: a short link. `swahidi.dev/bjj` forwards to the BJJ app (see "Domain").
- `.banlist` (**local only, git-ignored, never commit it**): the patterns that must never appear in the published files. See "Content rules".
- `HANDOFF.md`: this file.

## Sections

In page order. The sticky top nav links to Skills, Work, Projects, How I work and Timeline; "SW" goes back to the top.

1. **Hero**: name, title, a two-sentence summary, and a GitHub button. In print the button is replaced by a plain-text line with the site and GitHub addresses.
2. **At a glance**: four score-style stat tiles (commits, merged pull requests, repositories, first year), an "As of December 2026, from GitHub" line, and the main languages as chips. The numbers are the ones a hiring manager can check on GitHub.
3. **Skills**: three cards, one per level (Advanced, Proficient, Working). Each card says what the level means in one line, then lists skills with one line of evidence each. The evidence is what makes the level believable; don't add a skill without it. In print, only the skill names show, three levels side by side.
4. **Selected work** (2026, current job, all generic): three **case studies**, each with an outcome headline in gold, then Challenge → What I did → Impact, a Role line and tags: safe AI in incident response, a firewall that protects without blocking customers, and alerts people trust. Then an **"Also in 2026"** box with six one-paragraph items (secure developer access, customer onboarding and offboarding, moving a core service to containers marked "in progress", reporting for leadership and compliance, AI in the delivery process, deployments without stored passwords). Written for hiring managers: business outcomes in plain language, **no figures**, and claims kept to what the evidence supports (see "Content rules").
5. **Outside work**: a volunteer card for an unnamed nonprofit's Azure platform, then AirBot, Discord bots, deal alerts and the BJJ app (linked, it's public). The bots and scrapers are private repos, described but not linked. In print, only the nonprofit, AirBot and BJJ cards show.
6. **How I work**: reviewable pull requests; guardrails before autonomy; AI coding agents directed with written standards and hooks, with their output verified and shared code going through pull requests. Hidden in print.
7. **Timeline**: one line each for 2023–2025, then 2026 by quarter (Q1–Q4). On phones the quarters drop below the year and use the full width; in print they sit in a 2×2 grid.
8. **Footer**: "Figures from GitHub, December 2026." Update the month whenever the numbers are refreshed. Hidden in print, where the "As of" line carries the date and source.

## Architecture notes

- **Look: retro 8-bit**, by the owner's request (December 2026). It replaced a first version that reused bjjstrength's tokens and Barlow fonts. Keep the content's tone professional; the retro part is the styling only.
- **Fonts** (both SIL OFL 1.1, licences in `fonts/`):
  - **Press Start 2P** for the name, section headings, level names, stat values, years, the nav "SW" and the button. It is drawn on an 8-unit grid, so **keep its sizes at multiples of 8px** (8, 16, 24, 32, 40) or its pixels blur. Text shadows on it are one font pixel (size ÷ 8).
  - **VT323** for everything you read (body 22px, 21px on phones). It has no bold, so `<b>` is styled by color, not weight (`font-synthesis:none`). Ligatures are off because its "fi"/"fl" ligatures look broken.
- **Palette** (one dark "screen" theme, no light variant on screen): `--bg` navy, `--surface` panel navy, `--ink` cream, `--muted` lavender-grey, `--edge` pixel-border blue, `--drop` hard shadow. Accents each have one job: `--gold` headings and numbers, `--cyan` links and tags, `--pink` markers, labels and the cursor, `--green` filled meter blocks. All text colors pass WCAG AA on both backgrounds (lowest: pink labels at 5.7:1). `--edge` is decorative framing (about 2:1) and is never the only cue for anything.
- **Pixel boxes** (`.card`): a 4px border with notched corners, made of four offset box-shadows, plus a hard drop shadow. Shadows take no layout space, so cards carry a 4px margin and grids use wide gaps. The GitHub button uses the same trick and presses down 6px on `:active`.
- **CRT scanlines**: a fixed, faint `repeating-linear-gradient` overlay on `body::after` with `pointer-events:none`. It is removed under `prefers-contrast: more` and in print.
- **Skill meter**: an HP bar of three blocks preceded by "LV". Filled blocks are solid green; empty blocks are hollow (muted outline), so filled vs empty reads by shape as well as color. The level is also spelled out next to it, so the meter is `aria-hidden`. Under `forced-colors` it switches to system colors.
- **Layout**: one column, 780px max. Name: 40px, 32px below 760px, 24px below 520px, so it never overflows. Below 640px the stat tiles go 2×2 and the skill/work label columns stack. Below 520px the "SW" home link is hidden and the nav tightens so all five section links fit from 360px up (at 320px it scrolls a little).
- **Print stylesheet** (`@media print`, `@page` margins 10mm × 14mm): black on white, pixel fonts kept, shadows and scanlines dropped, cards get plain 1.5pt borders. Hides the nav, section intro lines, tags and footer. Body text about 11.5pt; Skills shrink to names only, three levels across; case studies run full width with run-in labels; "Also in 2026" in two columns; How I work and the hobby project cards are hidden; 2026 quarters in a 2×2 grid. Cards never split across pages. Checked with a pagination simulation in headless WebKit: 2 pages on US Letter (about 110px to spare) and A4 (about 160px to spare). **If you add content, re-check print**: an extra line can push it to three pages.
- **Favicon**: `icons/icon.svg` is 16×16 pixel art (gold "SW", pink drop shadow, navy notched square with a 1px border ring so it shows on dark tabs), drawn with `shape-rendering="crispEdges"`. It was generated from a 5×7 bitmap per letter; edit the bitmap idea, not individual paths. Never put a double hyphen inside an SVG comment: it is invalid XML and breaks the whole icon.
- **No manifest, no service worker**, unlike bjjstrength. Nobody installs a portfolio or reads it offline, and leaving them out means there's no cache constant to bump on every deploy.
- **Safe areas**: `viewport-fit=cover` with `env(safe-area-inset-*)` padding. The nav sticks below the top inset.
- **Motion**: smooth anchor scrolling and the blinking cursor after the job title, both only under `prefers-reduced-motion: no-preference`.

## Content rules (the most important section)

The page is public and names the owner, so employer work must not identify the employer.

1. **Employer work is described generically.** Never publish any of the following:
   - the employer's name, or its domain or email addresses (including the owner's work email);
   - repository or organization names from employer accounts;
   - ticket or work-item IDs;
   - Azure resource, subscription or environment names;
   - customer or partner names;
   - colleagues' names or GitHub handles;
   - specific firewall rule IDs.

   Generic product names (Azure, Bicep, Container Apps, PagerDuty, Octopus Deploy, and so on) are fine. "A B2B SaaS company" is the most specific the employer gets.
2. **No "gaps" or "areas to improve" section.** This was decided deliberately; the audience is hiring managers.
3. **Levels stay honest.** Every skill needs a line of evidence from real work. Don't raise a level without new evidence. Results stay qualitative unless there is a real number behind them; don't invent percentages.
   **Claims stay precise** too. Wording that matches the evidence: he contributed workloads to an existing landing zone (he didn't build it); the AI agents are Microsoft's Azure SRE Agent, which he governed and rolled out (not agents he built); the provisioning work is backend automation (the API and UI were out of scope, so not "self-service"); the Container Apps move has no traffic cutover yet ("in progress"); and "How I work" describes review as it actually happens (agent output verified, shared code through pull requests) rather than claiming a second reviewer on everything. Keep internal costs off the page (for example the AI agent's monthly spend).
   **No specific figures from employer work** (the owner's choice, December 2026): describe outcomes in plain business language for hiring managers, not metrics or tool jargon. Years and quarters are fine. The exact numbers stay in the private inventory as interview talking points.
   The evidence behind every claim is in a **private** inventory outside this repo: `../aboutme-notes/2026-inventory.md` (names the employer, customers and colleagues, so never copy it in here). Update it when adding new work.
4. **The ban-list check is automatic.** The patterns live in the local, git-ignored `.banlist`, because the list itself names the things it bans; publishing it would leak exactly what it protects. The owner's local `guardrails` checks enforce it:
   - a git pre-push hook blocks any push whose added lines, file names or commit messages match `.banlist`, blocks committing `.banlist`, and blocks pushing at all if `.banlist` is missing;
   - Claude Code is blocked from writing a banned term into this repo in the first place.

   On a fresh clone, recreate `.banlist` from the owner and run `sh ../guardrails/install_git_hooks.sh` before pushing. A manual check, if ever needed: `grep -inEf .banlist index.html HANDOFF.md`.
5. **Contact details**: GitHub only, for now. Never the work email. Add LinkedIn or a personal email only if the owner asks.

## Refreshing the numbers

Run these as the account owner (`gh auth status` should show `DirtBikeJunkie`). The search API only sees what the logged-in token can see, so run them with access to the employer org, or the employer work drops out of the counts.

```bash
# Commits (search only indexes default branches, so this is a floor; the page says "250+")
gh search commits --author DirtBikeJunkie --limit 1000 --json repository,commit > commits.json
jq length commits.json                                          # total commits
jq -r '.[].commit.author.date[:4]' commits.json | sort | uniq -c # commits per year
jq -r '.[].repository.fullName' commits.json | sort -u | wc -l   # repositories

# Pull requests
gh search prs --author DirtBikeJunkie --limit 1000 --json repository,state > prs.json
jq length prs.json                                              # all PRs
gh search prs --author DirtBikeJunkie --merged --limit 1000 --json repository | jq length  # merged PRs

# Languages for one repo (bytes per language); repeat per repo and sum
gh api repos/<owner>/<repo>/languages
```

- The search API has a secondary rate limit. If you get HTTP 403, wait a few minutes before the next query.
- `commits.json` and `prs.json` contain employer repo names: keep them out of this folder (or delete them after) so they can't be committed.
- Round down in the stat tiles ("250+", not "251") so the page stays true as the numbers drift.
- Update the "As of" line, the footer month, and the timeline if a new year has started.

Figures as of December 2026: 251 commits (2023: 23, 2024: 6, 2025: 4, 2026: 218), 13 repositories, 88 PRs of which 83 merged, first commit 2023. The 13 counts repositories with indexed commits; adding repositories that only have PRs gives 14. The page uses the conservative 13.

## Domain

The site lives at **https://swahidi.dev/**. The old `https://dirtbikejunkie.github.io/aboutme/` redirects there automatically.

- **Registrar and DNS: Cloudflare** (owner's account). `.dev` renews yearly at Cloudflare's at-cost price; keep auto-renew on.
- **Records** (all must be **DNS only / grey cloud**: a proxied, orange-cloud record stops GitHub issuing or renewing the HTTPS certificate):

  | Type | Name | Value |
  |---|---|---|
  | A | `swahidi.dev` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
  | AAAA | `swahidi.dev` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
  | CNAME | `www` | `dirtbikejunkie.github.io` |

  Quick check: `dig +short A swahidi.dev @1.1.1.1` must return the four GitHub addresses above. Cloudflare addresses there mean a record got proxied.
- **`CNAME` file** in the repo root (contents: `swahidi.dev`). GitHub created it when the custom domain was set. **Don't delete it**: without it the custom domain stops working.
- **HTTPS**: GitHub issues and renews the certificate (Let's Encrypt). "Enforce HTTPS" is on. `.dev` only works over HTTPS, so if the certificate ever fails the site is unreachable rather than insecure.
- **Domain verification**: recommended so nobody else can claim the domain for their own Pages site. Add the domain under github.com → Settings → Pages, and put the TXT record GitHub shows (`_github-pages-challenge-DirtBikeJunkie`) in Cloudflare DNS.
- `bjjstrength` is unaffected: it stays at `dirtbikejunkie.github.io/bjjstrength/` (there is no user-site repo, so a project's custom domain doesn't move other projects).
- **Short links**: `swahidi.dev/bjj` is a tiny redirect page (`bjj/index.html`: meta refresh plus `location.replace`, keeping any `#hash`) that forwards to the BJJ app. To add another, copy that folder and change the URL. **Never move bjjstrength itself onto swahidi.dev** (a custom domain on it, or turning this repo into the `DirtBikeJunkie.github.io` user site so projects appear at `swahidi.dev/<repo>/`): either changes its origin, and the app keeps all of the owner's data in `localStorage`, which is tied to the origin and has no backup. The data would be stranded at the old address.

## Deploy

GitHub Pages serves `main` from the repository root.

1. The pre-push check runs automatically: the ban-list, plus this site's rules (pixel-font sizes in 8px steps, no figures in Selected work, no JavaScript, valid SVG icons, `CNAME` still `swahidi.dev`). It blocks the push and says what to fix.
2. Commit to `main` and push. No branch, no cache bump.
3. Wait for the Pages build: `gh api repos/DirtBikeJunkie/aboutme/pages/builds/latest --jq '.status,.commit'`.
4. Check it's live: `curl -sI https://swahidi.dev/` returns 200, `curl -sI https://swahidi.dev/fonts/vt323-400.woff2` returns 200, and `curl -s https://swahidi.dev/ | diff -q - index.html` reports no difference.

## Previewing locally

```bash
python3 -m http.server 8000   # from this folder, then open http://localhost:8000/
```

The owner reviews on their phone, so screenshots are taken with headless WebKit (Playwright, the same setup bjjstrength used), at 390px and 1280px, plus print media. Serve over HTTP, not `file://`: WebKit won't load the web fonts from `file://`, and every measurement then comes out wrong. When the layout changes, check the page for horizontal overflow, console errors and font 404s, and re-run the print pagination check.

## Constraints and preferences

- Zero build, a single HTML file, no JavaScript unless there's a real need (a few lines at most).
- Audience is hiring managers: skimmable, evidence over adjectives, no gaps section.
- The AI-assisted workflow is a strength to present, with human review on every change.
- The look is retro 8-bit (owner's choice). Keep new elements consistent with it: pixel fonts at 8px multiples, square corners, notched pixel boxes, hard shadows, the existing accent roles.
- Public repo: everything committed is published. The content rules apply to commit messages too.

## History

- December 2026: created from an assessment of the account's GitHub activity (commits, PRs and languages across 13 repositories, 2023 to 2026). The design was carried over from bjjstrength, with a top nav instead of a bottom tab bar and a print stylesheet so it doubles as a résumé.
- December 2026, same day: restyled as a retro 8-bit site at the owner's request (Press Start 2P + VT323, dark navy palette, pixel boxes, HP-bar meters, scanlines, pixel-art favicon). Content unchanged except the "As of" line, which now also says the figures are from GitHub.
- December 2026: moved to the custom domain `swahidi.dev` (Cloudflare Registrar and DNS, GitHub Pages HTTPS). The profile README at `DirtBikeJunkie/DirtBikeJunkie` links here.
- December 2026: rewrote Selected work as three case studies plus an "Also in 2026" list, and Timeline with 2026 by quarter, from a review of the year's PRs, commits and AI-assistant history. Tightened every claim to match the evidence, added the volunteer nonprofit work, AirBot and the World Cup bot, and moved Skills and How I work wording onto the same evidence.
- December 2026, later: removed all specific figures and rewrote Selected work, Skills and the 2026 timeline in plain business language for hiring managers.

## Suggested next steps

1. Optional: LinkedIn and/or a personal email in the hero (ask the owner first; never the work email).
2. Optional: email forwarding (Cloudflare Email Routing, e.g. `hi@swahidi.dev` to a personal inbox), which would give the hero a contact link without publishing a personal address.
3. Yearly (or before a job search): refresh the numbers, the timeline and the "As of" line using the commands above.
4. If the profile README (`code/src/DirtBikeJunkie/README.md`, repo `DirtBikeJunkie/DirtBikeJunkie`) changes, it follows the same content rules and ban-list check.
