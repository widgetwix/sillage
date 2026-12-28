# Sillage

Sillage (n): the trail a scent leaves behind.

A small web app that finds a hotel's signature scent and shows its notes, character, where to buy it, and similar perfumes.

Public app: https://claude.ai/artifact/1UBdbarAMtZH153yG3PFtn

This repository is a copy of the app, last updated December 28, 2026. The app on claude.ai is updated separately.

## Files

| File | What it holds |
|---|---|
| `index.html` | The whole app: page, styles and code |
| `hotels.js` | The searchable list of 1,129 hotels |
| `scents.js` | Researched hotel scents, how firmly each is supported, and where to buy it |
| `engravings.js` | The note illustrations |
| `fonts.css` | The two embedded typefaces |

There is no build step and there are no dependencies to install. Keep the five files in one folder and open `index.html` in a browser.

## What works outside Claude

- Search, built-in scents, favorites, the fragrance wheel, and Ask Claude with the paste box.
- The live search does not run outside Claude. Visitors use Ask Claude instead, on their own account.
- The PDF download uses Claude's download feature and needs a small change to work elsewhere.

## Rules for scent data

- Do not guess. A scent is added only when a page says so about that hotel or its brand.
- A scent that belongs to another single hotel is left out, even within the same brand.
- Never add an API key to these files.

## Fonts

La Belle Aurore (headings) and Spectral (text), both from Google Fonts.

Independent of the hotels and perfume houses named here.
