# Haifa 3D

Look at the city of Haifa in 3D from above, walk its streets, or fly over it like a pigeon. It runs in the browser, on a computer or a phone.

**Open it:** https://shushy245.github.io/haifa-3d/

- **Map:** drag to move, scroll or pinch to zoom. The first menu jumps to well-known places.
- **Walk:** press Walk (הליכה), then tap a street. W A S D move you, the arrow keys or dragging look around. The pace button (קצב) switches between a walk and a boar's run, and holding Shift swaps the two.
- **Where am I?** While you walk, and when you fly low, the name of the street stands at the top in Hebrew, Arabic and Russian, as far as OpenStreetMap knows it.
- **Pigeon:** press Pigeon (יונה). W and S fly the way you look, A and D sideways, E up, Q down, and Shift is faster. Land (נחיתה) sets you down on your feet, Map (מפה) takes you back.
- **On a phone:** a pad on the screen moves you, and dragging looks around.
- **Share (שיתוף):** sends a link to exactly what you see. On a phone it opens the share sheet, on a computer it copies the link.
- **Languages:** the page opens in Hebrew. A menu changes it to Arabic or Russian. Nobody whose language it is has read those two yet, so corrections are welcome.
- **Search (חיפוש):** type a street or a place in Hebrew, English, Arabic or Russian. The search runs inside your browser. It knows streets, not house numbers.
- **Slow, or short of memory?** Pick the low quality (איכות: נמוכה) in the quality menu.

Something wrong? [Report a problem](https://github.com/shushy245/haifa-3d/issues).

## What is here

- `index.html`: the whole viewer in one file, with the lines and names of the streets in it. It loads CesiumJS 1.148.1 from jsDelivr.
- `places.json`: the list of streets and places that the search uses. The page carries its own copy.

## Credits and licences

- **3D mesh:** Haifa Municipality GIS, 2026. It is streamed from a public ArcGIS layer. No part of it is stored here.
- **Street map, search list and street names:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). `places.json`, and the copy of it inside `index.html`, and the street lines there (`HAIFA3D_STREETS`), are extracts of OpenStreetMap data (their `taken` fields say from when), available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **3D engine:** [CesiumJS](https://cesium.com/platform/cesiumjs/), Apache License 2.0.
- **Inside the page:** React, React DOM, scheduler and Zod, MIT License. Their notices are at the end of `index.html`.
- **The viewer's own code:** © 2026 Shalev Shushy. All rights reserved.
