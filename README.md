# Happy New Year from Canada

A walkable 3D New Year card that runs in the browser, on phones and computers.

**[Open the card](https://rushikeshawad.github.io/happy-new-year-canada/)**

![A snowy night scene with a glowing 2027 sign, Niagara Falls and a city skyline](canada.jpg)

## What's inside

- A skating rink with a glowing 2027, and places from coast to coast around it: Niagara Falls, Toronto, Vancouver, the Rockies, the Prairies, the North, Québec City, New Brunswick, Prince Edward Island, Nova Scotia, and Newfoundland and Labrador
- A 50 second opening tour that visits every place by name, which you can tap to skip
- Four views: look, walk, ride the train, fly behind a bush plane. Tap Walk from the train or plane to step off right where you are
- Night, morning and dusk, with northern lights at night
- Villagers who skate, wave and cheer, and a polar bear who waves hello while her cubs play
- A fireworks finale and Auld Lang Syne

## Send it to a friend

Tap **Send a card**, or write the link yourself. Put their name after `#` and yours after `~`, for example `#Holly~Nick`. Names stay in the link and the browser, and are never sent to a server.

## How it works

Everything is in `index.html`: the page, the scene and the animation loop. `three.min.js` is the [Three.js](https://threejs.org) library. There is no build step, and there are no 3D model files or audio files.

- **Water, ice, snow, rock and wood** are worked out in shaders, so there are no large textures to download.
- **Mist, snow and swaying trees** are moved by the graphics chip.
- **Repeated shapes** are drawn together, shadows are drawn once, and sharpness drops automatically on slower phones.
- **Reduced motion** is respected, and devices without 3D get a picture with the greeting and a working Send a card button.

Ideas are welcome as issues.

## Run it locally

```
git clone https://github.com/RushikeshAwad/happy-new-year-canada.git
cd happy-new-year-canada
python3 -m http.server
```

Then open http://localhost:8000.

## Licence

MIT, see [LICENSE](LICENSE). You're welcome to use and change this card, as long as you keep the copyright notice. The map shapes in the `MAP` constant are the exception, they stay under the Open Database License, as noted below.

## Credits

Idea and direction by [Rushikesh Awad](https://github.com/RushikeshAwad). Code written with Claude, by Anthropic.

Map shapes: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), simplified. The shape data in the `MAP` constant in `index.html` is available under the [Open Database License](https://opendatacommons.org/licenses/odbl/).

Three.js is used under the MIT licence, see `three.LICENSE.txt`. Fonts: Berkshire Swash and Nunito, from Google Fonts.

This is a personal greeting card, not affiliated with or endorsed by any place shown.
