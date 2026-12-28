# WVY Templates

3D website templates made with three.js, plus lighter motion templates. Each one lives in its own folder as a single HTML file, with no 3D models or image files. Shapes, materials and movement are all made in code.

## Oddfruit

[![A cloth banner and four strange fruit hanging on cords while the camera flies from one to the next](oddfruit/preview.gif)](oddfruit/index.html)

A full website for a made-up studio that grows fruit out of things that don't grow. A cloth banner blows on a washing line between yarn clouds and a painted sky. Scroll and the camera flies to each fruit, pulls focus and stretches its title, then a list of the harvest and a footer finish the page.

| Malachite pear | Leopard peach | Titanium apple | Fluted lemon |
| --- | --- | --- | --- |
| ![Pear](oddfruit/slide-1.jpg) | ![Peach](oddfruit/slide-2.jpg) | ![Apple](oddfruit/slide-3.jpg) | ![Lemon](oddfruit/slide-4.jpg) |

**Make it yours:** open [`index.html`](oddfruit/index.html). The page text is plain HTML. Sky colours, the banner word and its colours are at the top of the script, and camera shots are marked `EDIT ME`.

**How it was made:** [`oddfruit.skill`](oddfruit/oddfruit.skill) explains every part and what to change.

**Controls:** scroll to travel, move the pointer over the banner to push the cloth, click a fruit to swing it. Press Roam to look around with the mouse, fly with W A S D, Q and E, scroll to zoom, and Shift and scroll to change the aperture. Hold still for 3 seconds and the camera wanders by itself.

## Yarn Flamingo Titles

[![A knitted flamingo in purple grass while the words Your Brand Here knit themselves together](yarn-flamingo-titles/preview.gif)](yarn-flamingo-titles/index.html)

A flamingo knitted from thousands of yarn stitches stands in purple grass, under a sky that keeps painting itself in brush strokes. Scroll through three slides. On each one the camera moves to a new angle and the title knits itself out of flying stitches.

| Your Brand Here | Your Message Here | Your Logo Here |
| --- | --- | --- |
| ![Slide 1](yarn-flamingo-titles/slide-1.jpg) | ![Slide 2](yarn-flamingo-titles/slide-2.jpg) | ![Slide 3](yarn-flamingo-titles/slide-3.jpg) |

**Use your own words:** open [`index.html`](yarn-flamingo-titles/index.html) and change the text inside the three `<h2>` tags. The new words knit themselves.

**How it was made:** [`yarn-flamingo-titles.skill`](yarn-flamingo-titles/yarn-flamingo-titles.skill) explains every part and what to change.

## Clean Motion

[![A headline and orange circle animating on a dark card](clean-motion/preview.gif)](clean-motion/index.html)

A five-second looping title card. Click to pause.

**Make it yours:** edit the text in [`index.html`](clean-motion/index.html), and the colours and loop length at the top.

**How it was made:** [`clean-motion.skill`](clean-motion/clean-motion.skill).

## Controls for Yarn Flamingo Titles

| Do this | To |
| --- | --- |
| Scroll | Change slides |
| Hover | Focus the lens on what is under the pointer |
| Drag | Look around |
| W A S D, Q and E | Fly |
| Shift and scroll | Zoom |
| Hold still for 3 seconds | Let the camera run itself |

## Run it

Download the repo and open a template's `index.html` in a browser. It needs internet, because three.js and the fonts load from jsDelivr and Google Fonts. The scenes are heavy, so a computer with a graphics card works best.

## Credits

[three.js](https://threejs.org) (MIT License) and the [Caprasimo](https://github.com/docrepair-fonts/caprasimo-fonts) font (SIL Open Font License 1.1). Oddfruit uses the [Anybody](https://fonts.google.com/specimen/Anybody) and [Figtree](https://fonts.google.com/specimen/Figtree) fonts (SIL Open Font License 1.1).
