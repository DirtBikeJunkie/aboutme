# About Me Page: Handoff

## What this is

A one-page portfolio site (`index.html`) for Shariq Wahidi, Cloud Platform & SRE Engineer on Azure. It is written for **hiring managers**: strengths, skill levels with evidence, selected work, and side projects. Printing it gives a two-page résumé.

It is built like `bjjstrength` (same owner, sibling folder): one hand-written HTML file, no framework, no build step, served by GitHub Pages at `https://dirtbikejunkie.github.io/aboutme/`.

The content comes from a review of every commit and pull request GitHub could find for the account, personal and employer repositories alike (see "Refreshing the numbers").

## Files

- `index.html`: the entire site (HTML and inline CSS, no JavaScript), about 420 lines.
- `fonts/`: self-hosted Barlow / Barlow Condensed woff2 (latin subset), copied unchanged from `bjjstrength/fonts/`.
- `icons/icon.svg`: the favicon, an "SW" monogram in the accent blue, drawn as strokes so it doesn't depend on installed fonts.
- `.banlist` (**local only, git-ignored, never commit it**): the patterns that must never appear in the published files. See "Content rules".
- `HANDOFF.md`: this file.

## Sections

In page order. The sticky top nav links to Skills, Work, Projects, How I work and Timeline; "SW" goes back to the top.

1. **Hero**: name, title, a two-sentence summary, and a GitHub button. In print the button is replaced by a plain-text line with the site and GitHub addresses.
2. **At a glance**: four stat tiles (commits, merged pull requests, repositories, first year), an "As of" line, and the main languages as plain chips. The numbers are the ones a hiring manager can check on GitHub.
3. **Skills**: three cards, one per level (Advanced, Proficient, Working). Each card says what the level means in one line, then lists skills with one line of evidence each. The evidence is what makes the level believable; don't add a skill without it.
4. **Selected work**: six cards from the current job, each Problem → What I did → Result, with small tags. All described generically (see "Content rules").
5. **Side projects**: the BJJ training app (linked, it's public) and two private repos (Discord bots, deal alerts) that are described but not linked.
6. **How I work**: reviewable pull requests, human review on every change, and AI coding agents presented as a strength (both using them and building them).
7. **Timeline**: one line per year, 2023 to 2026.
8. **Footer**: "Figures from GitHub, December 2026." Update the month whenever the numbers are refreshed.

## Architecture notes

- **Tokens shared with bjjstrength**: `--bg`, `--surface`, `--ink`, `--muted`, `--line`, `--mat` (accent blue), `--mat-soft`, `--radius`, `--shadow`, plus `--glass` for the nav. Keep the two sites visually related; if bjjstrength's palette changes, consider changing this one too.
- **Theming**: light by default; dark overrides apply under `prefers-color-scheme: dark`, or when `data-theme="dark"` is set on `<html>` (`data-theme="light"` forces light). Both dark blocks are wrapped in `@media screen`, so **print is always light** whatever the device theme. No theme toggle is shipped.
- **Skill meter**: three 18×8px segments with a 2px gap. Filled segments use `--mat`; empty ones use `--meter-track`, a lighter step of the same blue. The colors were checked with the `dataviz` skill's validator (`--ordinal`): the empty step clears 2:1 against the card in both modes. The level is always printed as a word next to the meter, so the meter is `aria-hidden` and never the only signal. Under `forced-colors` the segments switch to system colors.
- **Layout**: one column, 760px max. Below 640px the stat tiles go 2×2 and the skill/work label columns stack. Below 420px the nav links tighten so all six fit on a 390px phone without sideways scrolling.
- **Print stylesheet** (`@media print`, `@page` margins 10mm × 14mm): hides the nav, the section intro lines and the tags; shrinks type to about 9.4pt; puts the work cards two across with run-in labels, and How I work / Timeline in columns. Cards never split across pages. Checked with a pagination simulation in headless WebKit: 2 pages on both US Letter (about 35px to spare) and A4 (about 50px to spare). **If you add content, re-check print**: an extra line can push it to three pages.
- **No manifest, no service worker**, unlike bjjstrength. Nobody installs a portfolio or reads it offline, and leaving them out means there's no cache constant to bump on every deploy.
- **Safe areas**: `viewport-fit=cover` with `env(safe-area-inset-*)` padding, same as bjjstrength. The nav sticks below the top inset.
- **Motion**: the only motion is smooth anchor scrolling, enabled only under `prefers-reduced-motion: no-preference`.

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
4. **Run the ban-list check before every push.** The patterns live in the local, git-ignored `.banlist`, because the list itself names the things it bans. Publishing it would leak exactly what it protects.

   ```bash
   grep -inEf .banlist index.html HANDOFF.md && echo "STOP: banned term found" || echo "clean"
   ```

   It must print `clean`. If `.banlist` is missing (for example on a fresh clone), recreate it from the owner before pushing anything. Never commit it.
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

Figures as of December 2026: 251 commits (2023: 23, 2024: 6, 2025: 4, 2026: 218), 13 repositories, 88 PRs of which 83 merged, first commit 2023.

## Deploy

GitHub Pages serves `main` from the repository root.

1. Run the ban-list check (above). It must print `clean`.
2. Commit to `main` and push. No branch, no cache bump.
3. Wait for the Pages build: `gh api repos/DirtBikeJunkie/aboutme/pages/builds/latest --jq '.status,.commit'`.
4. Check it's live: `curl -sI https://dirtbikejunkie.github.io/aboutme/` returns 200, and `curl -sI https://dirtbikejunkie.github.io/aboutme/fonts/barlow-400.woff2` returns 200.

## Previewing locally

```bash
python3 -m http.server 8000   # from this folder, then open http://localhost:8000/
```

The owner reviews on their phone, so screenshots are taken with headless WebKit (Playwright, the same setup bjjstrength used), at 390px and 1280px, light and dark, plus print media. When the layout changes, check the page for horizontal overflow, console errors and font 404s, and re-run the print pagination check.

## Constraints and preferences

- Zero build, a single HTML file, no JavaScript unless there's a real need (a few lines at most).
- Audience is hiring managers: skimmable, evidence over adjectives, no gaps section.
- The AI-assisted workflow is a strength to present, with human review on every change.
- Keep it visually related to bjjstrength (tokens, fonts, accent blue).
- Public repo: everything committed is published. The content rules apply to commit messages too.

## History

- December 2026: created from an assessment of the account's GitHub activity (commits, PRs and languages across 13 repositories, 2023 to 2026). The design was carried over from bjjstrength, with a top nav instead of a bottom tab bar and a print stylesheet so it doubles as a résumé.

## Suggested next steps

1. Optional: LinkedIn and/or a personal email in the hero (ask the owner first; never the work email).
2. Optional: a custom domain (add a `CNAME` file and the DNS record, then update the canonical and `og:url` tags).
3. Yearly (or before a job search): refresh the numbers, the timeline and the "As of" line using the commands above.
4. Optional: a profile README at `DirtBikeJunkie/DirtBikeJunkie` (name, title, three bullets, a link here), under the same content rules.
