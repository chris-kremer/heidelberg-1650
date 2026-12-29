# Draft 08 · Offline checks

All checks below used the saved Draft 08 map. Comparisons used the preserved Draft 07 file. Both have eight starts. The map and guides describe an alternate-history Heidelberg built with the game's existing scenery. The slot numbers on the plans match the field map.

## What changed

### 1 · Palace and garden

The [palace plan](schloss.jpg) shows the north-court passage between the Schlosskapelle and the Friedrichsbau. The two new flights climb five steps each. They connect 37 ordinary wall-walk tiles and six battlement tiles on the two wings. Removing the stairs from the routing test cuts off the new walks. The ground route to the river terrace stays open. The wall sections use slot 3, matching the existing Schlosswache.

Twelve garden beds flank the path to the grotto. The courtyard, Stückgarten, south gate, eastern terrace, grotto and Großer Altan all passed local two-way route checks. The neutral scenery records matched their picture references and flat ground footprints. Buildings used as scenery provide no workers or goods.

### 2 · Bridge and western quay

The actual crossing between the two abutments is still a ford. The number of shallow tiles in this span fell from 327 to 98. The four original bridge stairways remain accessible. The new retaining walls use the slots associated with the nearby bridgeheads.

For the local clearance test, every tile of a square group had to be able to take the same step simultaneously, with a return path. On the central corridor from the northern approach to the southern gate, 7×7 passed and 9×9 failed in Draft 07. In Draft 08, 11×11 passed and 13×13 failed. This tests that particular stretch. The approach to the Schlangenweg also has a new opening cut into the lower edge of the rock. With the three other river crossings closed, the final map keeps all eight keep approaches connected when each step needs a free 5×5 neighbourhood. A 7×7 neighbourhood does not work all the way from the keeps.

All four river crossings still work individually with the others closed. Closing every crossing separates the two banks. The western island still needs both channels. The two short new quays create no additional crossing. The Marstall courtyard passed local movement checks in both directions along the river and between the Hauptstraße and the quay.

### 3 · Hunting and logging

All 48 deer have live type-44 unit records in four groups of 12. Checks cover the group membership bits, leaders, starting positions, terrain heights, home positions, visibility fields and the AI hunting counters. All start in reachable terrain, clear of vegetation and keep clearance. [The hunting guide](hunting.jpg) shows the starting clearings and test sites.

The hunting survey counts overlapping 3×3 centres on level, unoccupied ground, outside keep clearance, at least eight and less than 18 game tiles from the local herd centre. Each entire footprint must fit within its keep radius. The Königstuhl clearing gives Keep 4 **89 positions**, up from one. Keep 3 retains 81, down from 85. The selected Keep 4 test position is eight tiles from the herd centre, down from 18.7. Neither count is a number of simultaneous huts.

Two trees came out for the garden terraces. Nineteen plants moved around the new clearings and marshes. All 3,392 trees have an adjacent reachable cutting position, even under a separate test that excludes climbs over eight height units. All twelve logging sites passed the 3×3 movement check. With twelve woodcutter huts placed, the shortest path to a cutting spot measured two to six steps per hut.

| Height 130 and above | Draft 07 | Draft 08 |
| --- | ---: | ---: |
| Clear, level 5×5 positions | 17,298 | 17,361 |
| Clear, level 9×9 positions | 12,334 | 12,342 |
| Trees | 1,615 | 1,615 |

The counts exclude obstructions and disconnected ground. Footprints can overlap. The steepest terrain step is still 16.

### 4 · Economy and reach

The stricter survey uses the [editor’s 90-tile build radius](https://github.com/rustamNSU/shcde-map-editor/blob/4b42bdaf9e0b6dc13637c1a36eae70a7002be8aa/editor/castle_areas.py) from each keep access point. It checks every tile of the footprint. A standard placement call alone had missed two quarries, three ox tethers and one iron mine extending outside the radius in the Draft 07 recommendations.

In the [new quarry layout](quarry-guide.jpg), Keeps 6 and 7 each take two quarries on the foothill seam. The northern bonus mine layout also shifts one mine by one tile. The stone and iron seams themselves retain their shapes and counts.

A single scratch copy accepted **124 building placements** with no overlap and no out-of-radius footprints. The test included 28 quarries, 28 ox tethers, 24 iron mines, eight orchards, eight markets, eight granaries, eight hunters’ posts and twelve woodcutter huts. All entrances and the 28 linked stone-pile loading areas stayed connected. These buildings are left for players to construct.

| Local access | Draft 07 | Draft 08 |
| --- | ---: | ---: |
| Keep 1 · possible pitch positions | 37 | 38 |
| Keep 2 · possible pitch positions | 0 | 12 |
| Keep 5 · possible pitch positions | 0 | 7 |
| Keep 6 · possible pitch positions | 77 | 73 |
| Pitch across the map, tiles | 841 | 841 |
| Lowland stone and iron, tiles | 602 / 0 | 602 / 0 |
| Hill stone and iron, tiles | 3,362 / 2,074 | 3,362 / 2,074 |

The pitch survey counts full 4×4 patches of level, reachable pitch inside each radius. These are terrain candidates. The offline editor does not support placing a working pitch rig on the pitch flag. Each of the four high keeps retains exactly one full orchard-sized plot inside its radius. No lowland keep has a complete iron-mine footprint inside its radius.

## File integrity and limits

The map decoded and repacked unchanged across 175 sections. Regenerated navigation matched the saved grids. The eight distinct starts, player references and entity coordinates passed validation.

The live game was unavailable. The comparisons are map diagrams, with placement overlays explicitly shown. They cannot establish how the engine renders the scenery, whether deer stay visible, how AI players build, or how hunters and woodcutters behave in a match.

**Map SHA-256** `58ed236fd574127c88f66f8504a52f48e987918f082552d61c8800c5e2dfad5c`
