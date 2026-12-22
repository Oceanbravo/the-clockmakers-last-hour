# The Clockmaker's Last Hour

An original point-and-click escape room in three connected rooms, built as a
single self-contained HTML file. No build step, no libraries, no network.

## Play

Open `index.html` in any desktop browser (double-click it — `file://` works).
It runs fully offline.

You wake in the foyer of clockmaker Elias Hart's house. Every clock has
stopped at five to midnight and the front door is sealed by his three-dial
lock. Explore the **Foyer**, **Study** and **Conservatory**, chain four locks
together, and get out. A first run takes roughly 5–15 minutes.

## Controls

- **Mouse:** click the glowing points to examine and interact. Click an
  inventory item to select it, then click where to use it. (Clicking a lock
  while carrying the right item also works.)
- **Keyboard:** Tab moves between glowing points, Enter/Space activates.
  On the safe keypad, digits, Backspace and Enter work directly.
  Esc closes any panel.
- **Hint button:** three tiers per objective — a nudge, a stronger hint, and
  finally the plain answer. Hints are counted, not punished.
- **Restart** resets the house at any time.

The header tracks your time, mistakes (wrong codes, wrong items, wrong dial
combinations) and hints used. The victory screen reports all three and gives
you a rank.

## The puzzle chain (spoilers)

1. **Key lock — the study door.** Elias's note on the foyer table says the
   study key is "where guests wipe their feet": under the foyer rug.
2. **Code lock — the iron safe.** The foyer plaque says Hart & Daughter was
   established in **1893**; Elias's journal says his daughter Mabel was born
   that same spring and the safe combination is the year she turned
   **eighteen**. 1893 + 18 = **1911**. Inside: a spare ceramic fuse.
3. **Item lock — the conservatory latch.** Rusted shut. The oil can in the
   foyer coat pocket frees it.
4. **Power + symbol lock — the front door.** The fuse box in the
   conservatory is screwed shut (screwdriver in the study desk drawer);
   fit the spare fuse to power the dial lock. Each room keeps one verse of
   the order — foyer clock: *I. The Moon keeps the first watch*; study
   portrait: *II. The Gear turns second*; conservatory fountain:
   *III. The Bell tolls last*. Set **Moon – Gear – Bell**.

Every clue needed is inside the house, and the Notes panel records each one
as you find it.

## Technical notes

- One file: `index.html` (inline CSS + vanilla JS + inline SVG artwork).
- No CDN, no web fonts, no images, no network requests, no tracking,
  no WebGL, no audio/video. Works from `file://`.
- All artwork is original vector drawing; icons are system emoji.
- Screenshots in `screenshots/` are real captures of the running game
  (hero foyer first).
