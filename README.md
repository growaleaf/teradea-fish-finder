# Harvest Moon: Echoes of Teradea - Fish Finder

Static page for a player standing at the water who just hooked something and wants region, season, bait, size and shipping price in a few seconds.

Two views: a "what bites this bait?" picker that lists every fish taking a chosen bait, sorted by catalog number; and a sortable, searchable, filterable catalog table of all parsed fish, one row per fish, with an expandable row for each fish's full Fishing Spots list and Catch Conditions text.

## Data

Parsed from `../source.html` (bloxodes.com, "All 63 Fish and How to Catch Them in Harvest Moon: Echoes of Teradea", https://bloxodes.com/wiki/harvest-moon-echoes-of-teradea/fish, fetched 2026-12-07; page itself says "Updated on November 15, 2026") via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../build_data.py`.

`parse.py` reads the full HTML (not the pre-stripped text file, since the text file's "Read more" truncation drops some fish's full Regions list -- the HTML's underlying `whitespace-pre-line` divs hold the complete, untruncated text even though the rendered card visually clamps it). It splits the document into one block per `<article id="item-...">` card, pulls each `<dt>`/`<dd>` fact pair, and strips the "Read more" button markup rather than treating its text as data.

63 fish parsed, numbers run 1-63 with no gaps or duplicates, no anomalies. "Best Season" and "Catch Conditions" are `null` (not the literal "-") whenever the source page shows "-" for that fish -- that is a real null, not a missing field, since roughly half the roster has no special season preference and about half has no catch condition beyond its listed bait and spots. "Fishing Zone Points" is usually a number but is the literal string "Not in the Fishing Zone" for Lava Crayfish and Lava Mosquitofish, exactly as the source states; this tool never invents a number for those two.

## Files

- `index.html` -- the page
- `data.js` -- the 63 fish's region/season/price/points/size/bait/catch-condition/spots data (also usable from Node via `module.exports`)
- `test.js` -- known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
