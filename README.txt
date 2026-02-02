MAP 1 (continent to Ontario) quick start

Files
- map1.html
- canada_provinces.geojson

Run locally
1) Open a terminal in this folder.
2) Start a small local server:
   python3 -m http.server 8000
3) Open:
   http://localhost:8000/map1.html

What is already real
- Canada provinces and territories boundaries load from canada_provinces.geojson.
- Ontario is clickable and zooms correctly.
- Sarnia and Kincardine markers are included and the Places step fits both locations.

Indigenous territories overlay
- This loads live from Native Land Digital and requires an API key.
- Toggle the overlay, paste your key, and the map requests territories that intersect a Canada bounding box.
- If you plan to publish, confirm you meet Native Land Digital conditions and include the required attribution line.
