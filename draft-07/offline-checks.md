# Heidelberg, 1650 · Draft 07

## What the saved file contains

The map has eight starts, four ways across the river and a palace at the middle elevation. Its 175 sections decoded and repacked byte for byte. The independent navigation calculation matched the saved movement grids. All placement tests used temporary copies, so the sites are empty when you start.

The test environment had no running copy of Definitive Edition. These checks cover file structure, placement and pathfinding. Only a game session can confirm the pictures, visibility of wildlife, hunter and lumberjack behavior or how the AI builds.

## Altstadt and Schloss

The Altstadt and Kornmarkt together have 100 intact scenery objects, including the churches, market, houses, wells and gardens. There are no burnt terrain cells. The 35 palace objects and nine garden objects include open masonry as well as standing buildings. The [site plan](schloss.jpg) labels 20 features. Neutral building pictures use the game's scenery records and may differ in appearance from their intended architectural roles.

The tests checked the occupied tiles, level foundations, picture references and collision flags against the exported file. Two-way routes passed along the Hauptstraße, Steingasse and riverfront and up the Burgweg. In the palace, the checks reached the Großer Altan, Stückgarten, south gate, east terrace and grotto. The paths used steps no higher than eight height units. Each of the four crossings also worked with the other three closed. The mill island crossing requires both of its shallow channels.

## Deer

The exported file contains **48 neutral deer** in four groups of 12. The reference [DE map builder](https://github.com/giulianowurster/stronghold-crusader-de-map-format/blob/main/map_builder/mapbuild.py) identifies these as unit type 44, group type 13. The checks matched each animal to its group, leader, membership bit, height, occupied tile and movement targets. They also checked the herd counters, graphics fields and hunting grid. Each group now points to its own block of members and home coordinates. Draft 06 had a shared starting offset. Whether that caused the missing deer in play remains unknown.

| Nearby keeps | Look here at the start | Native grid centre |
| --- | --- | --- |
| 1 and 2 | Southwest of Bergheim, toward Kirchheim | 405, 563 |
| 5 and 6 | Clearing northwest of Neuenheim | 250, 401 |
| 3 and 4 | High clearing on the Königstuhl ridge | 582, 421 |
| 7 and 8 | North of the Michaelskloster | 328, 225 |

All 48 starting tiles are clear of structures, vegetation and initial keep clearance. The nearest tree or shrub to a herd centre is over ten grid tiles away. The route from each keep approach to its local glade still worked with a 5×5 clearance check. All eight hunter’s posts and 12 woodcutter’s huts shown in the [guide](hunting.jpg) could be placed together with their entrances connected.

## Forest and terrain

| Saved grid measure | Draft 06 | Draft 07 |
| --- | ---: | ---: |
| Trees on the map | 2,827 | 3,394 |
| Slopes and middle elevations, heights 9–119 | 608 | 1,000 |
| Upper slopes and crests, height 120 and above | 1,402 | 1,672 |
| Low ground around Neuenheim, 89 overview units | 86 | 65 |
| Steep tiles with a 12–16 unit drop | 3,688 | 5,616 |
| Flat, open 5×5 positions at height 130 or above | 12,262 | 17,298 |
| Flat, open 9×9 positions at height 130 or above | 8,747 | 12,334 |

Positions can overlap. These counts measure the choices of where a building footprint could sit. The check excludes obstacles, tree clearance, gravel, water, resources, structures, units and disconnected ground. A specific building may have additional rules. The maximum height step remains 16.

All 3,394 trees have an adjacent cutting tile reachable from the four mountain keeps. A second check limited all steps, including the final approach to the tree, to eight height units. Every tree still had an approach. All 12 logging sites passed a 3×3 formation test from the keep approaches. With all 12 huts built in a separate test, their doors stayed connected to their keeps. Each had a cutting tile 2–6 steps away and 19–58 trees within 15 steps, depending on the site.

## Resources

| Lowland keep | Old stone | New stone | Old iron | New iron |
| --- | ---: | ---: | ---: | ---: |
| 1 · Bergheim | 274 | 137 | 210 | 0 |
| 2 · Kirchheim | 313 | 156 | 180 | 0 |
| 5 · Handschuhsheim | 320 | 160 | 224 | 0 |
| 6 · Neuenheim | 298 | 149 | 187 | 0 |
| **Total tiles** | **1,205** | **602** | **801** | **0** |

The odd-sized vein rounds down by half a tile. The hills retain 3,362 stone and 2,074 iron tiles. All six pitch pools retain their combined 841 tiles. Each mountain keep has one 10×10 patch of fertile ground. The green land within 20 tiles of the four lowland keeps, outside startup clearance, stayed unchanged.

The [quarry guide](quarry-guide.jpg) uses the placements tested in a shared temporary copy. It took 28 quarries with stone piles and ox tethers, 24 iron mines, eight orchards, eight granaries and eight markets. The entrances and loading points remained accessible. Each pitch pool also had a free 4×4 patch.

**Map SHA-256** `dda6a98cff192dbc5808af2b61989187bc4ef1be3f720332767d8da7e56259b3`
