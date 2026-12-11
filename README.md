# The Painted Cabinet — complete website source

Complete website export with a CSS-only About page. Its characters follow repeating paths, pause, and switch between walking and standing GIFs. There is no About-page JavaScript and no pause button.

## Open and edit

Extract the ZIP and open this folder in Sublime Text, VS Code, or another code editor.
No npm installation or build step is required. All HTML, CSS, JavaScript and local assets used by the website are included.

For local preview, run this command inside this folder (requires Python 3):

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. Use a local server instead of double-clicking index.html so the cabinet can communicate with its restaurant iframe.

## File guide

| File | Purpose |
| --- | --- |
| index.html | Cabinet homepage, object links and positions |
| style.css | Cabinet layout, font, hover scaling and wiggle |
| embed-fit.js | Fits the restaurant into the cabinet opening |
| cabinet-seasons.js | Rabbit buttons switch seasons |
| restaurant.html | Local p5.js scene entry point |
| restaurant.js | Restaurant drawing |
| seasons.js | Spring butterflies, summer sun/breezes, autumn leaves, winter snow |
| mySketch-seasons.js | Standalone combined restaurant sketch; website uses the two files above |
| yellow-creature.html | Illustrated world and hover hotspots |
| world-motion.js | Illustration animation |
| world-spots.js | Hover text boxes |
| world-clicks.js | Accumulating WHAT ELSE blocks and protected character area |
| bird.html | Swallow page, embedding Encounters from OpenProcessing |
| house.html | House page, embedding the p5.js Web Editor sketch |
| toad.html | About text, contact details, education, employment, exhibitions and skills |
| about.css | About layout, font, colors, character paths and walking/standing animations |
| assets/ | All locally used images, GIF animations, fonts and p5.js library |

The other object pages are intentionally blank. Rabbit buttons change the central season instead of navigating to their blank pages.

## External sketches

The swallow and house pages contain iframe embeds. Their underlying sketch source and external assets are hosted by OpenProcessing and the p5.js Web Editor and are NOT included in this ZIP. They need an internet connection and depend on those sketches remaining accessible:

- https://openprocessing.org/sketch/3079864/embed/?plusEmbedTitle=false&show=sketch
- https://editor.p5js.org/MyDearMoth/full/IsOYtQiFM

The cabinet restaurant and yellow creature world are included locally.

## Hosting

Upload the contents of this folder to a static web host, keeping the relative folder structure. index.html must be at the root of the chosen publishing folder.
For GitHub Pages, if these files are placed at the repository root, choose main and /(root). If placed inside docs, choose main and /docs. Do not upload only the ZIP or README.

## Notes

Edit these exported files directly; no historical artwork-generation scripts are needed.
About page colors: text #300303; background #C2BF5B. About font: AlteHaasGroteskBold.ttf. Cabinet/world font: Pixelta.ttf.
The characters respect the system reduced-motion preference. WHAT ELSE blocks reset when the page reloads.
Original artwork/font rights and the bundled p5.js license remain with their respective owners.

## Editing the CSS characters

In about.css, change --duration on .person (32s) and .creature (43s) to adjust speed. Edit person-route and creature-route to change positions. Matching positions at 25–40% and 65–80% create pauses. Keep walking-state and standing-state percentages aligned with those pauses. These are repeating paths, not random movement. The rest of the website still uses JavaScript where needed.
