# Repository Structure

## Purpose of the repository

This repository powers the public Engineering Social Justice website at `https://csufesj.github.io/`.

The repo serves two purposes at once:

- host the **current main site** from the repository root
- preserve **older yearly competition websites** in year-named folders

## Top-level model

Think of the repository in three layers:

1. **Root pages** = the current live GitHub Pages website
2. **Year folders** = archived snapshots of earlier yearly sites
3. **Shared assets** = images, PDFs, and styling used across pages

## Root folder = current live site

The root folder is the main website served by GitHub Pages.

Important root HTML pages:

- `index.html` - landing page and current competition homepage
- `about.html` - background on the ESJ initiative
- `compete.html` - competition details and project information
- `prize.html` - prize and award information
- `team.html` - team-related content
- `mentor.html` - mentoring information
- `winners.html` - previous winners summary
- `contact.html` - contact information
- `archive.html` - hub for older competitions

In practice, if someone says "update the website," they usually mean editing the root pages. At the moment, the root is the live 2027 site and `2026/` is the newest archived snapshot.

## Year folders = archived competition sites

Folders such as `2023/`, `2024/`, `2025/`, and `2026/` are archived versions of past competition websites.

Each year folder is generally a **self-contained snapshot** with its own copies of the main pages, often including:

- `index.html`
- `about.html`
- `compete.html`
- `prize.html`
- `team.html`
- `mentor.html`
- `winners.html`
- `contact.html`
- `archive.html`
- `esj.css`
- year-specific assets inside `images/`

These folders are meant to preserve what that year's site looked like rather than automatically inheriting future root-level changes.

## How archive.html fits in

`archive.html` in the root is the public entry point for older competitions.

Its job is to link from the current site to archived yearly sites such as:

- `2026/index.html`
- `2025/index.html`
- `2024/index.html`
- `2023/index.html`

A typical maintenance task is:

- move the previous current site into a new year folder
- add that new year to the root `archive.html`
- keep older year links working

Some yearly archive pages also link backward to older years, but the root `archive.html` is the main archive hub users should rely on.

## Shared assets and styling

Common shared resources in the root include:

- `esj.css` - primary stylesheet for the live site
- `images/` - logos, organizer photos, year-specific images, and related assets
- PDF files in the root - event materials, proceedings, and workshop files

The `images/` folder contains both general assets and year-specific subfolders.

## Content conventions

A few patterns appear repeatedly in the site:

- the navbar is duplicated across many HTML files
- comments like `Change this to reflect appropriate year` mark annual rollover points
- Google Forms links are hardcoded into the live homepage when forms are open
- Bootstrap is loaded from a CDN and used across the site
- archive folders may have slightly different markup or nav structure because they preserve the state of that year

## Mental model for updates

Use this rule of thumb:

- **Current competition update** -> edit files in the root
- **Past competition preservation** -> edit or create a year folder
- **Archive navigation update** -> edit `archive.html` in the root
- **Shared visual update** -> likely touch `esj.css` and possibly images

## What future maintainers should avoid

- Do not assume year folders automatically share root content.
- Do not update archived folders unless you intentionally want to change historical pages.
- Do not treat `archive.html` as an archive storage folder; it is a navigation page.
- Do not assume all years have identical markup, assets, or links.
