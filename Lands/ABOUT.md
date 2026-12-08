# Lands Tables

A 2d6 Terrain table at the top, with Kilometers/Watch (k/w) travel times.
A Watch is 4 Hours.

Like other Spark tables you can mix-and-match tables.
ie, A land may use 2 tables (say Elric.txt & Celtic.txt)
and roll an extra dice (or coin) to select between them, or alternate or...

### How Each Scale Changes the Table

**1 Mile** - Point-of-interest dungeon/wilderness crawl

Too granular. A 1-mile hex is a single hill, wood, or village—rolling 2d6 every mile creates noisy, fragmented patchwork unless you lock the roll for 3–5 hexes at a time.

**3 Miles** - (Sweet Spot) Classic Hexcrawl

Ideal fit. Roughly 1 hour of clear road walking across; matches real British parish/valley scale where river meadows (8), ancient woods (6), and moors (4) naturally sit side by side.

**6 Miles** - (Standard OSR) Regional sandbox campaign

Works well. Represents a half-day march. Extreme results (2, 3, 11, 12) act as the *defining hazard* of the hex rather than covering all 30+ square miles of it.

**12–24 Miles** - Kingdom/continental travel

Too broad. At this scale, Britain is only 15–20 hexes wide; individual features like limestone gorges  or coastal dunes get swallowed up into broader macro-regions.

### Practical Rule of Thumb for 3-Mile or 6-Mile Hexes

* **At 3 miles:** The 2d6 result *is* the whole hex. When the party enters it, that terrain defines sightlines, footing, and encounter tables for the entire hex.

* **At 6 miles:** Treat the 2d6 result as the **dominant feature** or **central landmark** of the hex (e.g., a result of `12: Limestone pavements, sunken karst gorges` means a dramatic karst gorge cuts through an otherwise hilly hex).

---

### Quick Table Calibration (5 km Hexes)

**5 km Hex Sweet Spot:** Switching to kilometres makes **5 km hexes** (flat-to-flat) effortless—open ground (`10 k/w`) crosses **2 hexes per watch**, typical countryside (`8 k/w`) crosses **1.5 hexes**, and woods or moors (`5 k/w`) cross **1 hex per watch**.

* **Standard Travel Day (2 Watches):** Double the `k/w` number for an 8-hour marching day (e.g., `8 k/w` = 16 km/day; `10 k/w` = 20 km/day).

* **Roads & Tracks:** Add **+3 k/w** (up to 13 k/w on a clear road).

* **Bad Weather:** Subtract **-2 to -3 k/w** (minimum 1 k/w) during heavy rain, snow, or dense fog.

Letting the map designer place rolled results is the classic "procedural assist" approach—it prevents chaotic polka-dot maps while still giving you the surprise of dice. To take that further and give your geography real hydrological and geological sanity (watersheds, rain shadows, elevation gradients) without bogging down in heavy simulation, you can layer in a few lightweight rules.

### 1. Elevation-First ("Spine & Basin")

Instead of rolling terrain in a vacuum, establish the skeleton of the map in two passes before rolling on the 2d6 table:

* **Draw the High Spine:** Sketch 1–2 jagged lines of mountains, granite peaks, or limestone uplands first. This defines the watershed.

* **Trace the Rivers Downhill:** Start rivers in the high spine and run them along hex edges toward the lowest point or coast. Remember: rivers merge as they descend, almost never split (except at flat coastal deltas).

* **Roll Within Bands:** Use your 2d6 table as a palette, or shift the roll based on where the hex sits relative to the spine and rivers (e.g., **-2** near the mountain spine to bias toward peaks, moors, and gorges; **+1 or +2** along river lines to bias toward watermeadows and wooded valleys).

### 2. The "1d6 Drift" (Adjacent Hex Continuity)

If you are generating hexes on the fly during play rather than pre-drawing the whole map, use the previous hex's 2d6 result as your anchor and roll **1d6** to step along the table:

* **1:** Step **-2** down the table (e.g., from `7 Rolling hills` toward `5 Granite peaks`).
* **2:** Step **-1** down the table.
* **3–4:** **Stay** on the exact same terrain type (creating natural 2–4 hex regions).
* **5:** Step **+1** up the table.
* **6:** Step **+2** up the table.

Because your 2d6 table is already ordered roughly by elevation and ruggedness (peaks/moors/bogs at 2–6, rolling hills in the middle at 7, valleys/downs/coast at 8–12), stepping by 1 or 2 naturally builds cohesive highlands, valleys, and coastlines without sudden cliffs appearing in flat farmland.

### 3. Cluster Rolling ("Roll 3, Paint Regions")

Roll **2d6 three to five times** to generate a regional "palette" for a macro-area (say, a 7-hex or 19-hex flower):

* Assign the **most common** roll as the background matrix (the majority of the hexes).
* Place the **next two rolls** as contiguous bands or clusters (e.g., a ridge of hills cutting across the middle, or a stretch of ancient woodland along the western edge).
* Treat any **rare extreme roll (2 or 12)** as a single, focal hex surrounded by transitional terrain.

### 4. Hex-Flower Navigation (Built-In Geography)

Arrange your 11 terrain results into a 19-hex "Hex Flower" where highlands sit at the top, lowlands/valleys in the middle, and coast/fens at the bottom. When moving into an unmapped hex, roll 2d6 to move one step on the Hex Flower (e.g., `12` moves straight up toward higher elevation; `2` moves down toward coast/wetlands; `6–8` stays roughly level). This guarantees you can never walk directly from a sea cliff into a granite peak without passing through hills or moors first.

### 5. The "Rule of Two Borders"

Keep your free-placement method, but add one sanity check: **no hex may share borders with more than two radically different elevations**. If a hex sits between `5 Granite peaks` and `8 Watermeadows`, whatever the designer rolls next must act as a plausible bridge (such as `6 Ancient woodland` or `10 Wooded valley`) rather than `11 Coastal dunes`.

---


### How to Make the Two Systems Click Together

* **2d6 Lands table handles the *Canvas* (Macro-Conditions):** Weather and Terrain set the baseline physics of the hex—visibility, footing, and `k/w` travel speed. Because these are continuous physical states, a bell curve (2d6) models them accurately.

* **D66 Spark table handles the *Spark* (Discrete Points of Interest):** Landmarks and places are singular, non-continuous discoveries. A flat 36-entry D66 table gives every weird ruin, shrine, or roadside inn an equal shot at appearing without forcing "common" landmarks to repeat endlessly across the map.

* **Designer Placement as the Filter:** Just as with terrain, letting the designer roll 2–3 results
from the D66 *Places* table for a region and slot them into the hexes where they fit best prevents absurd collisions (like dropping a lighthouse in a peat bog) while still forcing creative connections between the terrain and the spark.

### One Small Optional Tag to Consider

If you want to keep your D66 *Places* table completely untouched, you do not need to change a word of it. However, if you ever want a quick way to decide **how prominent** a rolled D66 Place is on your 5 km hex map, you can add a simple two-tier placement rule:

* **Visible Landmark (Seen from adjacent hexes):** High-ground or towering results (towers, standing stones, hillforts, beacons) are placed on ridges, downs, or peaks and act as navigation anchors.
* **Hidden Site (Found only when exploring the hex):** Low-lying or sheltered results (wells, holloways, sunken chapels, smugglers' caches) are tucked into woods, valleys, or bogs and require spending a Watch searching the hex to uncover.

Do you already have a density rule for how many D66 *Places* go onto a map (such as one per hex, or one per cluster of hexes), or are you leaving that entirely up to the map designer?

