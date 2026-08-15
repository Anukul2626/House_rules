# House Rules — Card Game Compendium

A single self-contained webpage (`index.html`) presenting 50 card games —
searchable, filterable by category, each opening into a full rules card
with objective, setup, how-to-play, a worked-example walkthrough of a
round, and the winning condition.

## Files
- `index.html` — the whole app (HTML + CSS + JS + game data, no build step,
  no server required). Just open it in a browser.
- `games-strategy-classics.json` — source data for the 13 classic
  trick-taking/family games (Spades, Bridge, Hearts, etc).
- `games-full-collection.json` — source data for the other 37 games
  (South Asian trick games, casino games, modern party games).

## Editing the games
`index.html` embeds the merged game data directly inside a `<script>`
tag as `const GAMES = [...]`. To add, remove, or edit a game:
1. Edit the two JSON files (or just add new game objects following the
   same shape: id, category, title, origin, players, deck, summary,
   rules: { objective, setup[], gameplay[], walkthrough[], winning }).
2. Re-merge them into the `GAMES` array inside `index.html`, replacing
   the array between `const GAMES = [` and the matching `];`.

## Categories → suits
Each category is mapped to a suit glyph and accent color in `app.js`
logic (inlined near the top of the script in `index.html`), inside
`CATEGORY_META`. Add a new category there if you introduce one.
