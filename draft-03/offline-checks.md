# Draft 03 · Offline test results

The exported map passed these checks. Stronghold Crusader: Definitive Edition was unavailable on the test computer. AI behaviour, trade profitability, troop movement in a live match and terrain rendering still need a game test.

## Starting economies

The table counts unobstructed farm terrain within 50 tiles of each keep centre, plus the stone and iron tiles in its two starting deposits. A deposit’s area measures building space. Production depends on the number of working buildings and their supply routes.

| Keep | Terrain | Farm tiles | Stone tiles | Iron tiles |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Plain | 3,223 | 273 | 193 |
| 2 | Plain | 2,265 | 292 | 172 |
| 3 | Hills | 100 | 525 | 302 |
| 4 | Hills | 100 | 527 | 309 |
| 5 | Plain | 2,394 | 250 | 183 |
| 6 | Plain | 2,728 | 289 | 169 |
| 7 | Hills | 100 | 518 | 342 |
| 8 | Hills | 100 | 562 | 323 |

All 400 elevated farmland tiles form four 10×10 plots. Each accepted an apple orchard in the editor. The plots are outside the keep clearance areas. Valley farms remain available to anyone who can hold the land.

On a temporary copy, all eight players received a market, granary and orchard. The same test placed 32 quarries with linked piles and ox tethers, plus 32 iron mines. All building access points had two-way routes to the keep entrances. Each of the six pitch pools had at least one reachable 4×4 site. The distributed map leaves all these building sites vacant.

## Crossings and castle

The table shows the shortest crossing for each pair of opposite-bank keep entrances. The test isolated each ford in turn and compared the shortest permitted routes on the exported movement grid. It counted a straight step as 1 and a diagonal step as √2. This estimates distance, not march time or AI decisions.

| South ↓ / North → | 5 | 6 | 7 | 8 |
| ---: | --- | --- | --- | --- |
| 1 | West | West | Bridge | Bridge |
| 2 | West | West | West | Bridge |
| 3 | West | Bridge | Bridge | Bridge |
| 4 | Bridge | Bridge | Bridge | East |

The ruined bridge led for 9 of 16 pairs, up from 6 in Draft 02. The west ford led for six and the east ford for one. Each crossing alone connected all eight starts. Closing all three separated the north and south banks.

Three routes into the Schloss courtyard remained open with movement restricted to the ruin itself. All eight keep entrances shared a connected region. The maximum adjacent change in ground height was 14 game units.

## File integrity

The offline editor decoded all 175 sections. Repacking the unmodified map produced identical bytes. The eight lord records, keep groups and lobby markers were checked. Recalculating the movement grid and region labels reproduced the saved values.

SHA-256 for `Heidelberg 1650 v3.map`

`c4c7621f62e8e16f02a9cf46adebab3dcc0b716a30e7f7af5ef7e7da3a81b4d9`
