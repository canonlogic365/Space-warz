# Space Warz ⚔️

An original space-saga shooter: you are a **Warden** knight with an energy blade and Flux powers, fighting the **Dominion Legion**. Built on the Planetfall engine.

**Play:** https://canonlogic365.github.io/Space-warz/

## Your powers
| Action | Keyboard / mouse | Controller | Phone |
|---|---|---|---|
| Blade swing (lunges at nearby enemies) | Left click | RT | FIRE |
| **Block** (blocked bolts can fly back and kill the shooter) | Hold right click | Hold LT | BLOCK |
| **Flux Push** (cone blast, launches troopers) | F | RB | PUSH |
| **Flux Pull** (yanks an enemy to you) | C | D-pad ← | PULL |
| Switch to blaster | 1 / 2 / wheel | Y | SWAP |
| Hover Bike | E near it | Hold X | USE |

Flux energy refills over time (push costs 35, pull 25).

## Factions
- **Wardens:** silver-and-blue armored knights (you and your squad)
- **Dominion Legion:** crimson-armored troopers with gold visors and blasters

## Dev
- Three.js r128 (`vendor/three.min.js`), shares the Planetfall engine; Space Warz systems live in the `SPACE WARZ systems` block of `index.html`.
- Saves use the `sw-` localStorage prefix so they don't clash with Planetfall on the same site.
- Test: `python3 -m http.server 8000` then `python3 tests/test_smoke.py http://localhost:8000/index.html`.
- Every push to `main` publishes to `gh-pages` automatically.
