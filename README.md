# Apartment Planner website

Open `index.html` to see the site. "Upload a floor plan" opens the planner (`app.html`) straight into the upload steps.

## Files
- `index.html`: the home page
- `app.html`: the planner app
- `bmc.js`: your Buy Me a Coffee link (one line to edit)
- `img/`: pictures used on the home page (rendered from the demo house)
- `icon-256.png`, `icon-512.png`, `favicon.ico`: the app icon
- `robots.txt`, `sitemap.xml`: help Google find the site

## Graphics
The 3D view has two modes, in the walkthrough menu (Esc or Menu) and in the planner's Graphics panel:
- **Low performance** (default for everyone): lighter shadows, simpler textures, lower resolution and less scenery, so it stays smooth on everyday laptops and phones.
- **High performance**: soft shadows from a sharper shadow map, detailed wood, marble and fabric, reflections and highlights, full resolution, rounder furniture and more trees outside.
Switching keeps your plan, furniture and settings. The choice is remembered in that browser.

## Updating the website on GitHub
- Upload everything in this folder, including the `img` folder. Drag the folder itself onto the upload page so GitHub keeps it as a folder.
- Don't delete the `CNAME` file in the repo; it links the site to apartmentplanner.me.
- Put your Buy Me a Coffee page in `bmc.js`. The coffee buttons stay hidden until you do.

## Notes
- The example apartment and the three sample plans are original drawings (not from any real listing).
- To redo the home page pictures, open `app.html?demo=house&capture=1`; it adds a few camera controls for screenshots.
