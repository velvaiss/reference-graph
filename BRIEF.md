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

**Gallery view**
- One headline per tag, most-used first, stacked vertically.
- Items stand on a shelf that scrolls sideways, with a short note (max 3 lines) underneath.
- An item with several tags appears on each tag's shelf.

**Look**
- Montserrat only: extra-bold headlines, light body text, tight line spacing.
- Strong big / small / medium contrast.
- Dotted canvas, light and dark mode. In the graph, pink marks only what is in focus. No outlines on text.

## Good to know

- Saved items live in the live version's private storage, not in this folder.
- A local copy saves to that browser only, and tag suggestions work only in the live version.
- Changing `index.html` here does not change the live version until it is updated there.
