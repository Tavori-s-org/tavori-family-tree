<!--
Maintainers: this file is loaded into every Claude Code session, so keep it short.
Add a line only for something Claude can't learn by reading the code, or after
correcting the same mistake twice. HTML comments like this one are stripped before
Claude reads the file. README.md (in Hebrew) is the full user guide.
-->

# Tavori and Gorsht family tree

A static Hebrew (RTL) genealogy site on GitHub Pages. No server, no build step for data,
and no npm dependencies. Keep it that way: plain ES modules and Node built-ins only.

## Commands

- Tests: `npm test` (Node's built-in test runner, `tests/*.test.js`)
- Local server: `npm start`, then open http://127.0.0.1:4173. Opening the HTML from disk
  can't load the JSON.
- After editing `templates/family.html`: `npm run build`

## Gotchas

- `tavori.html` and `gorsht.html` are generated from `templates/family.html` by
  `npm run build`. Never edit them by hand.
- Every JS and CSS reference carries a cache-busting `?v=YYYYMMDD-N` marker: in the HTML
  files, the template, and the `import` lines inside the `.js` files. After changing any JS
  or CSS, bump the marker to one new value everywhere, then `npm run build`. A missed file
  mixes old and new modules in visitors' browsers.
- The live site reads family data from the shared editor service (origin in `service.js`).
  `data/family.json` is the fallback copy. When you change the base dataset, the service's
  `lib/family.json` (in the separate `family-tree-service` checkout) must be updated too.

## Family data rules

- Leave any detail the family didn't provide empty. Never infer a birth surname from a
  parent's description, or a surname nobody gave.
- People with the same name are separate records, told apart by id and relationships.
  Never merge them automatically.
- Keep question marks in uncertain dates.
- Mark facts taken from MyHeritage with `source` and `sourceNote`. Don't import people whose
  names are hidden in the source.
- The repo and site are public, and Git history keeps everything. Add only details and
  photos the family agreed to share, and never add analytics or tracking.
