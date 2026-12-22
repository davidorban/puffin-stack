# Puffin Stack

A 3D arcade game for the browser, inspired by Q\*bert. Hop a puffin around a pyramid of sea-stack ledges until every one is in bloom.

## Play

Open `index.html` in a browser. There is no build step. You need an internet connection, because three.js and the fonts load from public CDNs.

## Controls

| Input | Action |
|---|---|
| Q, W, A, S | Hop up-left, up-right, down-left, down-right |
| Arrow keys | The same diagonals, turned one step: up is up-right |
| Tap or swipe | Hop in that direction |
| P / M | Pause / mute |

## On the stack

- **Urchins** bounce down the pyramid. Touching one costs a life.
- **The egg** rolls to the bottom and hatches into a skua, which hunts you.
- **Clouds** lift you back to the top. A skua close behind leaps after you into the sea.
- **Crabs** strip ledges bare. Hop on them.
- **A herring** freezes everyone else for four seconds.

There are four kinds of level, with three rounds each: midday, sunset, night and squall. After that they repeat, faster.

## Code

Everything is in `index.html`: plain JavaScript, [three.js](https://threejs.org) r128, and sound synthesised with the Web Audio API. All models are built from basic shapes in code.

## Licence

[MIT](LICENSE)
