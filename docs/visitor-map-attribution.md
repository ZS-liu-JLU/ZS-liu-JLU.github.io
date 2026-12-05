Visitor map data provenance

World boundaries
----------------
The local SVG uses the China-view world dataset maintained by JayMuShui,
derived from Surbowl's world-geo-json-zh. The source includes Taiwan within the
China feature and the source's South China Sea island/line geometry. It is an
open-source cartographic dataset, not an official approved standard-map image.

Repository: https://github.com/JayMuShui/chinese-global-compliant-geodata
Pinned revision: 3cf3485789876c37be6193bf2848cf9aaa40f758
Source: src/geojson/globe/world.json
SHA-256: 66bfe44ff831b3cb705f7c66ef4fcccf2a85d1badc29c30852922204158fcbab

The unmodified source is vendored at assets/data/map-source/world-cn.geojson.
The adjacent LICENSE contains the repository's MIT notice; README.md preserves
its upstream provenance and Surbowl Unlicense notice.

Projection and generation
-------------------------
Equirectangular, centered on 150 degrees east. The visible longitude interval
is [-30, 330], placing Europe/Africa on the left, Asia near the middle, and the
Americas on the right. SVG viewBox: 0 0 1000 500.

x = wrap360(longitude - 150 + 180) * 1000 / 360
y = (90 - latitude) * 500 / 180

Rebuild with Python 3 and Shapely 2.x:
    python scripts/build-visitor-map.py

The generator repairs invalid polygon topology, translates/clips complete
polygons to the new map window, and merges each region's adjacent pieces to
remove the old antimeridian seam. It retains source rings and small island/line
polygons without simplification. It does not hand-draw or substitute boundaries.
The central meridian is embedded on the SVG and read by visitor-map.js so the
marker projection always matches the generated map.

Visitor markers
---------------
Marker locations remain Natural Earth LABEL_X / LABEL_Y points from:
https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_110m_admin_0_countries.geojson
https://github.com/nvkelso/natural-earth-vector/blob/master/geojson/ne_50m_admin_0_countries.geojson

Natural Earth data is public domain:
https://www.naturalearthdata.com/about/terms-of-use/

110m source SHA-256: 6866c877d39cba9c357620878839b336d569f8c662d3cfab4cb1dbe2d39c977f
50m source SHA-256: 3e458fc036ad0a66411f2c1e6cac49c5d7bfb81cb1123bc513b22511a2b7fdeb

The 237 marker entries are approximate label positions, not visitor coordinates
or national capitals. FeedPulse region codes/counts remain unchanged. Taiwan,
Hong Kong and Macao retain their region-level markers and counts, with labels
identifying China and mapCode CN for the shared boundary highlight. Source
Somaliland/Northern Cyprus features use SO/CY for interaction; the source's
unassigned Siachen feature is drawn without an interactive visitor code.
