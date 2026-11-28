# Release notes

## 1.1.2

- New: **Export to Minecraft** (Pause menu, Windows build). Turns your world into a Minecraft Java 1.21.1 world, 1024 blocks tall, with biomes that follow its climate. Choose the scale (4 to 64 blocks per tile), the meters per block, how much to squeeze the mountains, the mods to take biomes from (vanilla, Biomes O' Plenty, Terralith, Create), the season, rivers, dry canyons and ravines, wetlands and the world border.
- The export window measures time and size on your own computer, shows a progress bar with the time left, and can be stopped and resumed. It can use several processes at low priority and leaves memory free for other programs. Large scales can take many hours.
- New, optional: if you have a drawn picture of your map, the export can follow its fine coastline and take the depth of the wetlands from its colours.
- Wetlands come out as flooded ground, including flooded forests with trees standing in the water.
- Terrain: beaches slope down to the sea, calmer grassy highlands with the jagged relief left to bare rock and snow, and rock strata that reach the core of the mountains.
- Known limit: some water in the exported world stays still until a block next to it changes.

Built from the same code as Meteori-k Mapper 0.8.2.

## 1.1.1

- New: map projections (Pause menu). The map, as the current view paints it, redrawn as equirectangular, Mercator, Robinson, Mollweide or a globe, saved as a PNG. For maps that run past the poles, you choose how to read the parts drawn twice, including as two different halves of the planet.
- New: rivers and lakes over any view, with a selector next to the lenses: main rivers only, or main and secondary.
- Changed: stronger rain shadows, and air that has lost its moisture leaves less rain. Some climates differ from earlier versions.
- New: where a place burns and freezes within a few weeks, simulated biomes turn to steppe or desert (a checkbox in the climate panel; it affects no place on an Earth-like planet).
- Fixed: on planets whose year differs from Earth's, rain was rescaled twice in the Koppen and Holdridge results, which erased steppes and deserts.
- Fixed: the water simulation no longer fills the map with tiny lakes near summits, and water surrounded by land is now a lake that drains to the sea.
- Fixed: the biome brush bar (now in folding groups) and the pause menu no longer overflow.

Built from the same code as Meteori-k Mapper 0.8.1.

## 1.1.0

Now on itch.io: https://meteori-k.itch.io/worldmaker

- New: time of day. A clock at the base meridian; every place lives its local hour. Temperature and sun height at dawn, noon, dusk and midnight, with the day and night range.
- New: tides change the climate in proportion to the time the land spends under water (cooler, more humid, rainier, less continental).
- New: orbit eccentricity and perihelion, so summers and winters are no longer equal.
- New: Holdridge+ (heat stress, best and worst season), Koppen polar class and hot-summer and late-winter suffixes, and a seasonal regime layer.
- New: per-tile metrics: sunshine hours, wet-bulb temperature, potential evapotranspiration, relative humidity, frost-free days.
- New: export the whole world as CSV or JSON (Pause menu), also as a download in the browser.
- New: altitude airbrushes (raise, lower, smooth) with soft edges and protected height ranges.
- Changed: a slowly rotating planet now spreads more heat toward the poles than a fast one (before, a 8-day and a 26-day planet gave the same result).

Built from the same code as Meteori-k Mapper 0.7.7.

## 1.0.1

- New: Import map (Pause menu, or Ctrl+Shift+I). Builds a whole world from a picture: a land/water mask, a grey height map, or a colour-coded hypsometric map (blue water, green to red altitude). Flat or Mercator pictures, adjustable grid detail, live preview, undoable with Ctrl+Z.
- Screenshots added to the README.

Built from the same code as Meteori-k Mapper 0.7.3.

## 1.0.0

First release of Meteorik WorldMaker, the free world-only edition.

- Planet and cosmos editor: star, size, mass, tilt, day and year, moons.
- Land, water, altitude, plates and biome painting.
- Climate simulation with circulation regimes, wind-carried moisture, rain shadows, ocean currents and thermal lag.
- Seasons, tides, rivers, snow and vegetation layers.
- Koppen and Holdridge biomes, extra biomes, resources per cell.
- Spanish and English interface.
- Windows build and a browser build (save and load through your browser's download and file picker).

Built from the same code as Meteori-k Mapper 0.7.2. The game features (countries, cities, turns, the world book and the AI narrator) are not included in this edition.
