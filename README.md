# Happy New Year from Canada

A walkable 3D New Year card that runs in the browser, on phones and computers. This is a work in progress, and feedback is welcome.

**[Open the card](https://rushikeshawad.github.io/happy-new-year-canada/)**

![A snowy night scene with a glowing 2027 sign, Niagara Falls and a city skyline](canada.jpg)

## What's inside

- A skating rink with a glowing 2027, and places from coast to coast around it: Niagara Falls, Toronto, Vancouver, the Rockies, the Prairies, the North, Québec City, New Brunswick, Prince Edward Island, Nova Scotia, and Newfoundland and Labrador
- Four views: look, walk, ride the train, fly behind a bush plane
- Northern lights, fireworks and Auld Lang Syne

## Send it to a friend

Tap **Send a card**, or write the link yourself. Put their name after `#` and yours after `~`, for example `#Holly~Nick`. Names stay in the link and the browser, and are never sent to a server.

## Reviewing the code

Everything is in `index.html`: the page, the scene and the animation loop. `three.min.js` is the [Three.js](https://threejs.org) library. There is no build step and there are no 3D model files.

The main goal now is to make it feel less flat, with better materials, lighting, water and movement, while staying smooth on a phone. Ideas are welcome as issues.

## Run it locally

```
git clone https://github.com/RushikeshAwad/happy-new-year-canada.git
cd happy-new-year-canada
python3 -m http.server
```

Then open http://localhost:8000.

## Credits

Idea and direction by [Rushikesh Awad](https://github.com/RushikeshAwad). Code written with Claude, by Anthropic.

Map shapes: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), simplified. The shape data in the `MAP` constant in `index.html` is available under the [Open Database License](https://opendatacommons.org/licenses/odbl/).

Three.js is used under the MIT licence, see `three.LICENSE.txt`. Fonts: Berkshire Swash and Nunito, from Google Fonts.

This is a personal greeting card, not affiliated with or endorsed by any place shown.
