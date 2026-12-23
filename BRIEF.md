# velvaiss references

A personal library for references and inspiration (links, photos, videos, notes), connected by tags. Works on desktop and phone.

- Live version: https://claude.ai/artifact/C79oe6XsoM7UBwwcLKv4Vk (private)
- Whole app: `index.html` (one file; d3 7.9.0 and Montserrat load from the internet)
- `.claude/launch.json`: local preview on http://localhost:8765 (needs Python)

## Decisions

**Tags**
- Every item needs at least 1 tag that I write or tap. Tapping an existing or suggested tag counts as mine.
- Claude suggests 3-6 tags (existing or new) when I add something. It never tags on its own.
- No preset tags or tag categories. No Claude-written titles or summaries.

**Graph view**
- References are picture cards in the image's exact proportions, never cropped or distorted.
- Every item is visual: links and notes can get a picture, and show a letter tile until then.
- Tags are the words themselves, sized by use.
- Lines run from edge to edge. Nothing overlaps (14px minimum gap, item names included).
- Hover or tap traces the connections and fades the rest.
- Up to 40 references (16 on a phone): every card is shown. Above that, the graph opens as a map of tags, each with its 3 newest covers.
- Tapping a tag opens its references, newest first. Tags can be combined ("Narrow by") and searched.
- Words open at a readable size, so a big graph is panned rather than shrunk. Positions are remembered per device.

**Gallery view**
- One headline per tag, most-used first, stacked vertically.
- Items stand on a shelf that scrolls sideways, with a short note (max 3 lines) underneath.
- An item with several tags appears on each tag's shelf.
- A shelf holds the 24 newest, then "See all". An opened tag or search shows everything, shelf under shelf.

**Look**
- Montserrat only: extra-bold headlines, light body text, tight line spacing.
- Strong big / small / medium contrast.
- Dotted canvas, light and dark mode. In the graph, pink marks only what is in focus. No outlines on text.

**Purpose (23 Dec 2026)**
- A personal working tool. Not a case study for now.

## Storage

- Claude version: one database row per reference, files kept as assets. Limits: 25,000 rows, 1 GB, 5,000 files, 32 MB per file. A photo uses 2 files (picture + preview).
- Anywhere else (Vercel, local): IndexedDB in that browser. No sync, and clearing browser data erases it.
- Photos over 2400px are saved at 2400px. Videos are kept as they are.
- Library button: space used, all tags, backup and restore (one .json file, works in both versions).

## Good to know

- Tag suggestions work only in the Claude version.
- Changing `index.html` here does not change the Claude version until it is updated there. Vercel follows the GitHub `main` branch.
