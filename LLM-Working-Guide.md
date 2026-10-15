# LLM Working Guide

## Goal of this page

This page is for future LLM sessions and human maintainers who want to make targeted edits quickly.

The repository is simple once the structure is known:

- root = current live site
- year folders = archived older sites
- `archive.html` = public archive navigation page

## Best starting assumptions

When asked to change the site, begin with these assumptions unless told otherwise:

- the live GitHub Pages site is in the repository root
- the current landing page is `index.html`
- previous yearly versions are stored in folders named by year
- `archive.html` links to older competition sites
- edits should usually preserve old year folders unless the task explicitly mentions them

## Current known state

- the repository root is the live **2027** site
- `2026/` is the newest archived snapshot of the previous live site
- root `archive.html` links to `2026/`, `2025/`, `2024/`, and `2023/`
- `winners.html` in the root includes 2026 as the newest previous winners section


## Common tasks and where to work

### Update current year content

Usually edit one or more of:

- `index.html`
- `about.html`
- `compete.html`
- `prize.html`
- `team.html`
- `mentor.html`
- `winners.html`
- `contact.html`

Homepage note:

- the root homepage news section keeps a hidden chronological source list and renders the last 3 items by default
- the homepage includes a `View all news` link to `news.html` for the full chronological list
- when adding or editing news cards, keep the source list ordered by date from earliest to latest so the displayed cards stay correct
- each visible news item should include a sortable `data-news-date` value in `YYYY-MM-DD` format

### Roll over to a new competition year

Typical workflow:

1. keep the previous live site as a snapshot in a new year folder
2. update the root pages for the new year
3. update visible year references in titles, headings, and nav text
4. update forms, dates, sponsors, winners, and announcements as needed
5. add the newly archived year to root `archive.html`

### Update archive access

Edit root `archive.html` when adding or changing links to older competitions.

### Update styling or shared assets

Check:

- `esj.css`
- `images/`
- PDFs in the root if the content is downloadable event material

Footer layout note:

- the live root pages use shared `body` and `main` layout rules in `esj.css` so short pages keep the footer at the bottom of the viewport
- prefer the shared layout approach over manual footer spacing hacks
- avoid reintroducing old footer-only spacing helpers such as `id="viewheight"`
- if one page still needs a little more breathing room above the footer, add small padding to that page's content block instead of changing the footer itself

## Repo-specific cautions

- Navbar content is repeated across multiple HTML files, so navigation changes usually need to be applied in several places.
- Archived year folders are intentionally historical; avoid broad refactors across all years unless explicitly requested.
- Some content is hardcoded, including forms and external links.
- The root homepage may include temporary announcement blocks, winner sections, or registration links that change each cycle.
- The root homepage news cards are intentionally filtered in the page script; preserve the hidden source list when updating announcements unless the pattern is intentionally being replaced.
- The live root site no longer relies on the old footer spacing hack; keep footer placement in shared layout rules and use page-level spacing only for local visual polish.

## Good prompts for future LLMs

### Site understanding prompt

"Read the wiki pages `Repository-Structure` and `LLM-Working-Guide`, then update only the current live site in the repository root. Do not modify archived year folders unless needed."

### New year rollover prompt

"Prepare the site for the next ESJ competition year. Preserve the previous site in a new year folder, update the root pages for the new year, and add the archived year to `archive.html`."

### Archive-only prompt

"Update only `archive.html` so the archive page links to all past competition years in chronological order."

### Styling prompt

"Adjust the shared live-site styling in `esj.css` and update any root pages affected by that styling change. Leave archived year folders unchanged unless they depend on the same asset."

## Recommended editing strategy

1. Identify whether the task targets the root live site, archived yearly folders, or the archive navigation page.
2. Read only the relevant pages first.
3. Preserve historical year folders by default.
4. Verify links between root pages and `archive.html` after changes.
5. If a task mentions "the current website" or "main page," prioritize the repository root.

## One-sentence repo summary

This repository hosts the current ESJ website from the root, stores older yearly sites in year-named folders, and uses `archive.html` as the main page for linking to past competitions.
