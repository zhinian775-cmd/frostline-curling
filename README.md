# Frostline Curling

An original, self-contained browser curling game. Pure static page — no
network requests, no build step, no external assets or libraries.

## Play

Serve the `game/` folder with any static server (or open `game/index.html`
directly) in a desktop browser:

```sh
npx serve game        # or: python3 -m http.server -d game
```

## How it works

- 3 ends, 4 stones per team per end. You play red, the AI plays blue.
  The first thrower alternates each end.
- After each end, the team with the stone closest to the button scores one
  point per stone that sits closer than the opponent's best stone.
- Stones that leave the sheet are out of play. Take-outs and draws both
  matter: clear the house when the AI is sitting shot, or draw behind
  cover to build position.

## Controls

| Input | Action |
| --- | --- |
| Mouse move | Aim (dashed line previews the curling path) |
| A / D or ← / → | Set curl direction and amount |
| Hold mouse, release | Charge power (white tick = draw weight) and deliver |
| Hold SPACE or mouse while sliding | Sweep: straighter line, longer glide |
| SPACE / click | Next end after scoring |
| R | Restart after the match |
| M | Mute collision sounds |

## The AI

The AI reads the house each throw: it draws toward the button (offsetting
for guards and compensating for curl drift) and switches to take-outs when
your stone is sitting shot. Its aim and weight carry realistic error, and
it sweeps its own stones when they run light.

## Files

- `game/index.html` — the whole game (inline CSS/JS, Canvas rendering)
- `screenshots/` — cover and gameplay captures
- `main.ts` — packaging entry point (Node 22 standard library only)
- `LICENSE` — MIT

All artwork is drawn procedurally on Canvas; the name and presentation are
original.
