# WVY Templates

3D website templates made with three.js. Each one lives in its own folder as a single HTML file, with no 3D models or image files. Shapes, materials and movement are all made in code.

**This is an open source collection, and it keeps growing.** New templates are added regularly. Take one, put in your own words, change it and build on it. Star or watch the repo to see new ones as they arrive.

Every template comes with:

- `index.html`: the whole website in one file
- `preview.gif` and stills, so you can see it before you open it
- a `.skill` file that explains how it was made and what to change

| Template | What it does |
| --- | --- |
| [Yarn Flamingo Titles](#yarn-flamingo-titles) | Three slides with titles that knit themselves |
| [Yarn Rockstar Fall](#yarn-rockstar-fall) | A scroll story: off a cloud, through a roof and up to the camera |

Have an idea for a template, or found a problem? [Open an issue](https://github.com/StarpowerTechnology/WVY-Templates/issues).

## Yarn Flamingo Titles

[![A knitted flamingo in purple grass while the words Your Brand Here knit themselves together](yarn-flamingo-titles/preview.gif)](yarn-flamingo-titles/index.html)

A flamingo knitted from thousands of yarn stitches stands in purple grass, under a sky that keeps painting itself in brush strokes. Scroll through three slides. On each one the camera moves to a new angle and the title knits itself out of flying stitches.

| Your Brand Here | Your Message Here | Your Logo Here |
| --- | --- | --- |
| ![Slide 1](yarn-flamingo-titles/slide-1.jpg) | ![Slide 2](yarn-flamingo-titles/slide-2.jpg) | ![Slide 3](yarn-flamingo-titles/slide-3.jpg) |

**Use your own words:** open [`index.html`](yarn-flamingo-titles/index.html) and change the text inside the three `<h2>` tags. The new words knit themselves.

**How it was made:** [`yarn-flamingo-titles.skill`](yarn-flamingo-titles/yarn-flamingo-titles.skill) explains every part and what to change.

### Controls

| Do this | To |
| --- | --- |
| Scroll | Change slides |
| Hover | Focus the lens on what is under the pointer |
| Drag | Look around |
| W A S D, Q and E | Fly |
| Shift and scroll | Zoom |
| Hold still for 3 seconds | Let the camera run itself |

## Yarn Rockstar Fall

[![A knitted rockstar leaps off a wool cloud and crashes through the roof of a house](yarn-rockstar-fall/preview.gif)](yarn-rockstar-fall/index.html)

A rockstar knitted from yarn stitches sits on a wool cloud, playing a flying V guitar. Scroll and he gets up and jumps. Stop scrolling and he keeps falling past the clouds. Scroll on and he crashes through the roof of a house, hits the floor behind the window, gets up, walks out of the front door and comes up to the camera. The words are knitted 3D letters, and the guitar collides with his body so it never cuts through him.

| Your Brand Here | Your Message Here | Your Logo Here |
| --- | --- | --- |
| ![On the cloud](yarn-rockstar-fall/slide-1.jpg) | ![Falling](yarn-rockstar-fall/slide-2.jpg) | ![Walking out of the house](yarn-rockstar-fall/slide-3.jpg) |

**Use your own words:** open [`index.html`](yarn-rockstar-fall/index.html) and change the three lines of `WORDS` at the top of the script. Letters, numbers and common punctuation work.

**What it is made of:** yarn, twisted wool, birch bark boards, glazed roof tiles, velvet, terrazzo, brass, wet pebbles, grass, corduroy hills and a sky of brush strokes that keeps repainting itself.

**How it was made:** [`yarn-rockstar-fall.skill`](yarn-rockstar-fall/yarn-rockstar-fall.skill) explains every part and what to change.

### Controls

| Do this | To |
| --- | --- |
| Scroll | Play the story, forwards or backwards |
| Stop scrolling in the fall | Keep him falling |
| Drag | Look around |
| Pinch on a trackpad, or Ctrl and scroll | Zoom |
| Hold still for 3 seconds | Let the camera run itself |

## Run it

Download the repo and open a template's `index.html` in a browser. It needs internet, because three.js and the fonts load from jsDelivr and Google Fonts. The scenes are heavy, so a computer with a graphics card works best.

## Credits

[three.js](https://threejs.org) (MIT License), and the [Caprasimo](https://github.com/docrepair-fonts/caprasimo-fonts) and [Figtree](https://github.com/erikdkennedy/figtree) fonts (SIL Open Font License 1.1).
