EMSPAC WEBSITE — LAUNCH PACKAGE
================================

WHAT'S IN THIS FOLDER
---------------------
24 HTML pages + styles.css + an /assets folder (logos).
Every page already has the logo and stylesheet embedded inside it,
so the site works even if styles.css or /assets go missing. Those
two are included as editable source.

HOW TO PUT IT LIVE (pick one)
-----------------------------
EASIEST — drag-and-drop hosting (free):
  1. Go to netlify.com  (or cloudflare pages, or render.com)
  2. Create a free account.
  3. Drag this whole folder onto the "deploy" area.
  4. Done — you get a live URL in ~30 seconds.
  5. To use your own domain (emspac.org), open the host's
     "Domains" settings and follow their steps.

OR — any web host / cPanel:
  1. Upload every file in this folder to your web root
     (usually public_html/ or www/).
  2. Keep the folder structure — assets/ must stay next to the
     HTML files.
  3. index.html is your homepage.

IMPORTANT: keep all 24 .html files in the SAME folder so the
menu links between them keep working.

BOARD OF DIRECTORS PHOTOS
-------------------------
The 13 director photos currently load directly from the original
site (emspac.org). They will appear automatically once the site
is live. If a photo ever fails to load, a lettered monogram shows
in its place, so the page never looks broken.

To host the photos on your OWN site instead (recommended long-term
so you don't depend on the old site):
  1. Save each director photo into  assets/board/
  2. In board.html, find each  src="https://emspac.org/.../image-N.jpeg?w=500"
     and change it to               src="assets/board/NAME.jpg"
  (The photo order in board.html matches the board order on the page.)

INTERACTIVE MAP (map.html)
--------------------------
The "EMS Station & Garage Map" page is a real interactive map showing
all 37 FDNY EMS stations, color-coded by division, with search and
division filters. It uses Leaflet + OpenStreetMap tiles, which load
from the internet — so the map only appears when the page is viewed
online (it won't show if you open the file offline from your desktop).
Once the site is live on any host, the map works automatically. No API
key or account is needed.

To add or correct a station, edit the STATIONS list near the top of the
map script inside map.html (each entry has number, name, borough,
division, latitude, longitude).

CONTACT / FORMS
---------------
- "Join" buttons open the EMSPAC Google sign-up form.
- "File an incident report" opens the EMSPAC Google report form.
- "Donate" links to the live donation page on emspac.org.
- Get Help / WhatsApp / email links all go to the real EMSPAC channels.
Nothing else needs configuring — it's a static site.
