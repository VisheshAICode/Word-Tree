# Word Tree

**I typed one word. It started to grow.**

An old typewriter writes four letters: t, r, e, e. Then a stem pushes out of the paper. It becomes a trunk, then branches, then a crown, higher than the machine itself. Everything is made of letters: the bark, the leaves, the flowers. Autumn comes, thousands of letters fall, and some of them know where they belong. They land on the page, one by one, and write a message.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A complete typewriter: 40 keys, 34 type bars, a carriage that moves with every letter
- A tree that grows from the word, branch by branch
- 4,600 leaves. Every leaf is a letter
- Autumn runs through the crown, then the letters fall on the desk and on the keys
- 92 of the leaves find their own place on the page and turn into ink
- Real shadows: look at the wall
- No image files, no 3D model files, no video footage

## Technologies

JavaScript, Three.js, WebGL and GLSL.

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Word_Tree.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `words.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Drag | Turn the camera |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Word, Grow, Autumn or Page |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

## Project structure

```
Word_Tree/
├── index.html
├── style.css
├── words.js            the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         camera, light, typing, controls
    ├── story.js        the word, the message, the timing
    ├── letters.js      draws thousands of letters at once
    ├── machine.js      typewriter, paper, desk
    ├── tree.js         branches, bark, leaves, the fall
    ├── finish.js       glow, film colour and grain
    └── typewriter.woff2
```

## Make it yours

- **Your own message:** change `PAGE` in `src/story.js`. Up to 6 lines, 24 characters each, small letters. The leaves will find the new places by themselves
- Another tree: the numbers in `branch` in `src/tree.js`, for example `kids` and `open`
- Other seasons: `green` and `gold` in `src/tree.js`

## Licence note

`words.js` contains Three.js (MIT licence) and the font Special Elite (Apache License 2.0).
