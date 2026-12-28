# Draft 04 · Offline test results

The final file passed the checks below. Live play in Stronghold Crusader: Definitive Edition is still unverified. In particular, check how the game draws the ruins, whether both bridgeheads can be manned, and whether the hill lords buy enough food. The artwork in the guides uses map symbols.

## River and streets

Every keep entrance can reach all seven others in both directions through any one of the crossings. Blocking all three separates the banks. This remains true with a 5×5 clearance check at each open crossing. Requiring a 7×7 clear square everywhere on the map disconnects some starts. Large groups may bunch up.

Shortest routes by opposite-bank pair, comparing the movement grid with just one crossing open at a time. Straight steps cost 1, diagonal steps cost √2. This estimates walking distance. The AI may choose other routes.

| South ↓ / North → | 5 | 6 | 7 | 8 |
| ---: | --- | --- | --- | --- |
| 1 | West | West | Bridge | Bridge |
| 2 | West | West | West | Bridge |
| 3 | West | Bridge | Bridge | Bridge |
| 4 | Bridge | Bridge | Bridge | East |

The ruined bridge leads for nine pairings, the western ford for six and the eastern ford for one. The four flights of bridge stairs and their wall walks share a reachable region with the keeps. The native walls use nearby player slots for ownership. The neutral ruins are scenery and cannot be garrisoned.

Separate two-way checks followed Hauptstraße, Steingasse, both waterfronts, Burgweg, Schlangenweg and Philosophenweg. Each test confined movement to a narrow strip along the route, excluded wall tops and allowed a maximum step of eight height units. The southern and eastern Schloss exits, garden path, summit trail and cloister opening passed the same test. The Heiligenberg illustration uses 175 consecutive legal moves from the bridge to the cloister.

## Terrain and ruins

| Feature | Ground height |
| --- | ---: |
| Neckar banks, Altstadt, Brückentor | 8 |
| Schloss courtyard and Philosophenweg terrace | 80 |
| Upper garden grotto | 116 |
| Michaelskloster and four hill keeps | 130 |
| Highest ridges on both banks | 156 |

On a north–south line through the bridge the northern crest rose from 77 to 155 and the southern one from 76 to 156. The largest ground step anywhere was 16. The street plan compares both drafts along the same bent line through the new landmarks.

The map has 311 placements from all 34 native ruin variants and 27 neutral scenic objects, including the surviving roofs, wells and garden pieces. The check compared native ruin picture references and sizes to the [DE format tables](https://github.com/giulianowurster/stronghold-crusader-de-map-format/tree/main/map_builder). It also checked the owner, occupancy, flat foundations, collision grid and separation from keep respawn areas. The 27 scenic objects use static picture references on neutral records. Their in-game appearance is experimental.

## Economy

Counts cover clear fertile tiles within 50 game tiles of the keep centre and mineral tiles within 28 overview units of each starter seam. Larger areas allow more room for buildings.

| Keep | Terrain | Fertile | Stone | Iron |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Plain | 2,719 | 301 | 231 |
| 2 | Plain | 2,444 | 344 | 198 |
| 3 | Hills | 100 | 523 | 356 |
| 4 | Hills | 100 | 562 | 367 |
| 5 | Plain | 2,447 | 352 | 246 |
| 6 | Plain | 2,086 | 327 | 205 |
| 7 | Hills | 100 | 566 | 390 |
| 8 | Hills | 100 | 594 | 368 |

- One 10×10 orchard fits at each of the four elevated starts. All 400 elevated farm tiles are outside the keep clearance areas.
- A temporary copy accepted 32 quarries with linked piles and ox tethers, 32 iron mines and a market, granary and orchard at each start. The check found a two-way route to every tested entrance and loading area. All six pitch pools had at least one reachable 4×4 site.
- A separate copy accepted 43 orchards together, nine or ten per lowland start and one per hill start. All entrances remained accessible. The fresh map has 3,048 trees and 350 shrubs, leaving 601 unused vegetation slots.

## File integrity

The offline editor decoded all 175 sections and rebuilt the original bytes. Eight lord records, keep groups and lobby markers passed. Recalculating navigation reproduced the saved movement and region grids.

SHA-256 for `Heidelberg 1650 v4.map`

`8c35def4c9c25114ded39b2ecf018d86239144b9afdf136c1f337e4896afb4f8`
