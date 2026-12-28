# Heidelberg, 1650

**Stronghold Crusader: Definitive Edition** · Eight players · Size 600 · Skirmish

An imagined Heidelberg after a siege. The Neckar has washed away the middle of the Alte Brücke. Two ruined gate towers still guard the road into town, and the watch on the opposite bank can see the climb to the monastery.

## Draft 05

[Download the map](https://github.com/chris-kremer/heidelberg-1650/raw/refs/heads/main/Heidelberg%201650%20v5.map) · [Field map](draft-05/field-map.jpg) · [Hunting and timber](draft-05/hunting.jpg) · [Altstadt and elevation](draft-05/altstadt.jpg) · [Heiligenberg route](draft-05/heiligenberg.jpg) · [Quarry guide](draft-05/quarry-guide.jpg) · [Test results](draft-05/offline-checks.md)

![Four crossings, four deer herds and eight keeps in the Neckar valley](draft-05/field-map.jpg)

### Playing the valley

- **Hunt at the forest edge.** Four herds of nine deer start between neighboring keeps. Look for the stag on the field map. Keeps 1 and 2 share the southern lowland herd, 5 and 6 the northern one, 3 and 4 the Königstuhl herd, and 7 and 8 the Heiligenberg herd. See [Hunters in the game manual](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/3024040/manuals/2483eddbccb05eec2676d6c8e80b7f7c5b0bb3e1/Stronghold_Crusader_Definitive_Edition_Manual_-_English_v1.01.pdf?t=1754066570#page=26).
- **Hill keeps 3, 4, 7 and 8** each have one orchard plot. Follow the new tracks to the timber clearings. Sell stone and iron for extra food. The mineral seams are about 9% smaller, with room for four quarries on each hill seam in the illustrated layout.
- **Plain keeps 1, 2, 5 and 6** have farmland right around the keeps and better access to riverside pitch. Each of their starter stone deposits fits two quarries in the illustrated layout.
- **For a north–south match**, try 1–4 against 5–8. The Alte Brücke is still the broadest crossing. Keep an eye on the smaller ford by the west gate, especially if you start at 1 or 6.

![Tested locations for hunters and woodcutters around the four herds](draft-05/hunting.jpg)

### A walk through the ruins

Start at the **Alte Brücke**. Four old piers mark the broad ford. Each bank has two stairways up to surviving wall walks. The **Speyerer Furt** lands just west of the Altstadt. From there, turn onto the quay or take the lane to Hauptstraße. The two outer fords still offer flanking routes.

**South bank** — Follow Steingasse past the ruined Heiliggeistkirche. Turn east for the market well or west along Hauptstraße toward the Peterskirche, the Mitteltor and the old arsenal on the water. Burgweg climbs to the palace courtyard. Look for the two broken round towers and the remains of the garden beyond the Pulverturm.

**North bank** — Climb the Schlangenweg above the bridge defenses. The Philosophenweg runs along the middle terrace. Turn west and take the forest trail past St. Stephan to the Michaelskloster. The route guide traces the climb on the saved movement grid.

![Plan of the Altstadt, Schloss and waterfront with a terrain comparison](draft-05/altstadt.jpg)

## Install and play

1. Download `Heidelberg 1650 v5.map`. If GitHub opens the file page, choose **Download raw file**.
2. On the Windows computer running the game, paste this path into File Explorer and copy the map there.

   ```text
   %USERPROFILE%\AppData\LocalLow\Firefly Studios\Stronghold Crusader Definitive Edition\Maps
   ```

3. Open and save the draft once in the game's Map Editor so it can refresh terrain and navigation data. Select the saved map for a skirmish.

**Test status** — The exported map passed [offline checks](draft-05/offline-checks.md). Live hunting, herd movement, AI decisions and rendering still need a game session. The game may clear some grass under and immediately around the keeps. The illustrated guides show suggested building sites. You choose where to build.

### Design references

The setting is alternate history. Street widths, the scale of the valley and the dates of the damage are adapted for play. The riverfront draws on [Merian’s Heidelberg panorama](https://commons.wikimedia.org/wiki/File:Heidelbergum1620.jpg), [the bridge and waterfront account](https://haidelberg.de/docs/ludwig-merz-heidelberg-stadt-am-fluss) and [the historical street plans](https://regionalia.blb-karlsruhe.de/frontdoor/deliver/index/docId/24828/file/BLB_Mumm_Heidelberg-Skizze_Domenico_Martinelli.pdf#page=3). The [Hortus Palatinus](https://www.schloss-heidelberg.de/erlebnis-schloss-garten/schloss-garten/garten/hortus-palatinus/) and [Heiligenberg site plan](https://www.verein-keltenwelten.de/wp-content/uploads/2022/02/Der-Keltenweg.pdf#page=5) informed the terraces and northern ruins.

The [Stronghold Crusader DE map format project](https://github.com/giulianowurster/stronghold-crusader-de-map-format/tree/main/map_builder) provided the native ruin, wall, terrain, herd and vegetation format references.

## Draft 04

[Download the map](https://github.com/chris-kremer/heidelberg-1650/raw/refs/heads/main/Heidelberg%201650%20v4.map) · [Field map](draft-04/field-map.jpg) · [Altstadt and elevation](draft-04/altstadt.jpg) · [Heiligenberg route](draft-04/heiligenberg.jpg) · [Quarry guide](draft-04/quarry-guide.jpg) · [Test results](draft-04/offline-checks.md)

The first draft with the expanded ruins, fortified bridgeheads and high terraces. It retains the three original crossings.

## Draft 03

[Download the map](https://github.com/chris-kremer/heidelberg-1650/raw/refs/heads/main/Heidelberg%201650%20v3.map) · [Field map](draft-03/field-map.jpg) · [Castle close-up](draft-03/schlossruine.jpg) · [Quarry guide](draft-03/quarry-guide.jpg) · [Offline test results](draft-03/offline-checks.md)

The previous draft has a smaller palace, a sparser Altstadt and lower ridges.

## Draft 02

[Download Draft 02](https://github.com/chris-kremer/heidelberg-1650/raw/refs/heads/main/Heidelberg%201650%20v2.map) · [Field map](field-map.jpg) · [Quarry guide](quarry-guide.jpg)

The previous draft has larger mountain meadows, wider flanking fords and a smaller castle ruin.

## Terrain and tools

The hills use [Mapzen elevation data](https://www.mapzen.com/blog/terrain-tile-service/) from tile N49E008, adapted for castle sites, quarries and river crossings. [European terrain sources](https://github.com/tilezen/joerd/blob/master/docs/data-sources.md) include EU-DEM, produced using Copernicus data and information funded by the European Union.

Map export and offline checks used the [SHC DE Map Editor](https://github.com/rustamNSU/shcde-map-editor/tree/4b42bdaf9e0b6dc13637c1a36eae70a7002be8aa). See the [map folder guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3537831731) for the Windows location.

The alternate-history ruin borrows its landmarks from [Heidelberg Palace’s site plan](https://www.schloss-heidelberg.de/fileadmin/Broschueren/Abrissplaene/ssg_schloss-heidelberg_kunstfuehrer-lageplan.pdf). The layout and scale are adapted for the skirmish.
