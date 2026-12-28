# Draft 06 · Offline test results

These checks used the exported file. The building tests ran on temporary copies so the starting map leaves all those sites open. The game itself still needs to confirm live hunting, deer movement, AI behavior and rendering.

## The new routes

- The Speyerer Furt has two separate shallow channels. With the three other crossings closed, removing either channel cuts the route. Troops can reach the island mill and tower. The central Alte Brücke remains the broadest crossing.
- All 22 deck tiles on each new lookout share the keeps’ two-way movement region. With stairs removed from the routing test, both decks became inaccessible. The two flights have five steps each. The north wall uses player slot 7 and the palace wall uses slot 3. The four older bridge stairways remain in place.
- Both lookout approaches and both paths through the vineyard rows passed the same local route test as the old streets. The Kornmarkt well and bakery have reachable adjacent ground. The route and foundation checks cover 55 new neutral objects, including the island and lookout ruins.
- Seventeen former patches of fertile ground became path tiles, fifteen near the north landing and two beside a vineyard. None was within 50 tiles of a keep entrance. Stone, iron, pitch and all four mountain orchards stayed in place.

## Hunting and timber

All 36 deer have distinct neutral unit records. The checks matched each group of nine to its leader, members, ground heights, starting coordinates and spawn point. All four herds start in the keeps’ movement region, clear of vegetation, buildings and keep clearance areas.

- A temporary copy accepted a hunter’s post for each player and four woodcutter’s huts on the ridges. All 12 entrances and all 36 deer remained reachable. The [hunting guide](hunting.jpg) marks those sites.
- The approach from each keep to its local herd still worked when limited to tiles with a clear 5×5 neighborhood. This check starts at the nearest qualifying tile outside the keep.
- All five woodland paths per ridge passed a two-way test along their length. Of the sampled tiles along the Heiligenberg paths, 1,093 of 1,093 had a clear 3×3 neighborhood, up from 579 in Draft 04. On the southern ridge, the count rose from 635 to 1,281 of 1,281. The map has 2,827 trees and 457 shrubs, including 95 shrubs on the vineyard rows.

## Economy

The plain keeps gained fertile ground close to the walls. Counts below cover a 20-tile radius and exclude cells that the game may repaint when it recreates the keep and camp.

| Keep | Draft 04 | Draft 06 |
| ---: | ---: | ---: |
| 1 | 329 | 830 |
| 2 | 96 | 830 |
| 5 | 194 | 830 |
| 6 | 215 | 824 |

From Draft 04 to Draft 05, stone fell from 5,019 to 4,567 tiles and iron from 3,159 to 2,875. Draft 06 retains all of Draft 05’s stone, iron and pitch locations. Each of the two minerals has ten contiguous deposits. The six pitch pools retain their 841 tiles.

The table covers unoccupied fertile terrain within 50 game tiles of each keep, before startup clearance, and mineral tiles within 28 overview units of each starter seam.

| Keep | Terrain | Fertile | Stone | Iron |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Plain | 4,155 | 274 | 210 |
| 2 | Plain | 4,544 | 313 | 180 |
| 3 | Hills | 100 | 475 | 324 |
| 4 | Hills | 100 | 516 | 338 |
| 5 | Plain | 4,184 | 320 | 224 |
| 6 | Plain | 3,400 | 298 | 187 |
| 7 | Hills | 100 | 522 | 353 |
| 8 | Hills | 100 | 547 | 336 |

- Each hill keep has a single 10×10 orchard plot outside the keep clearance area. One copy accepted 44 orchards together, ten per plain start and one per hill start. All entrances remained accessible.
- Another copy accepted 32 quarries with linked stone piles and ox tethers, 32 iron mines, and a market, granary and orchard at each start. The check found a two-way route to every tested entrance and loading area. Each pitch pool had a reachable 4×4 site. See the [quarry guide](quarry-guide.jpg).

## River and streets

Any one of the four crossings connects all eight starts when the other three are closed. Closing all four separates the banks. Routes through each crossing also pass a 5×5 clearance check from open ground near each keep. Requiring 7×7 clearance everywhere disconnects some starts, so large groups may bunch up.

These estimates compare each crossing in isolation. A straight step costs 1 and a diagonal step costs √2. The AI may choose a different route.

| South ↓ / North → | 5 | 6 | 7 | 8 |
| ---: | --- | --- | --- | --- |
| 1 | West | Speyerer Furt | Speyerer Furt | Speyerer Furt |
| 2 | West | Speyerer Furt | Speyerer Furt | Speyerer Furt |
| 3 | Speyerer Furt | Speyerer Furt | Alte Brücke | Alte Brücke |
| 4 | Alte Brücke | Alte Brücke | Alte Brücke | East |

The Speyerer Furt gives eight pairs the shortest route. The Alte Brücke is wider and has four stairways to surviving wall walks. Wall ownership uses nearby player slots. The neutral ruins are scenery.

Two-way route checks followed the new ford approach, Hauptstraße, Steingasse, both waterfronts, Burgweg, Schlangenweg and Philosophenweg. Each test confined movement to a narrow strip along the route, excluded wall tops and allowed a maximum step of eight height units. The southern and eastern Schloss exits, garden path, summit trail and cloister opening passed the same test. The [Heiligenberg guide](heiligenberg.jpg) traces 175 legal moves from the bridge to the cloister.

## Terrain and file integrity

The riverbanks and Altstadt sit at height 8, the Schloss and Philosophenweg at 80, and the Michaelskloster and four hill keeps at 130. Both ridges reach 156. The largest ground step anywhere was 16.

All 360 placements using the 34 native ruin variants and 33 neutral scenic objects passed occupancy and foundation checks. The scenic objects use experimental static picture references. The [DE format tables](https://github.com/giulianowurster/stronghold-crusader-de-map-format/tree/main/map_builder) were used to check the native ruin variants and herd records.

The editor decoded all 175 sections and rebuilt the original bytes. Eight lord records, keep groups and lobby markers passed. Recalculating navigation reproduced the saved movement and region grids.

SHA-256 for `Heidelberg 1650 v6.map`

`38f23468bc2eafe0f1e0f7fc874f3f0bec24ac7c1c5e2f49f1ae18d3b54d85b7`
