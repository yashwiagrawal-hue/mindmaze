# MindMaze: The Great Escape

A three-level arcade maze game set in a torch-lit lost temple. Find the hidden crystals, dodge the robot guard, and escape through the ancient gate before time runs out.

## How to play

- **Move:** arrow keys or WASD, one box per press. On phones, swipe or tap the on-screen pad.
- **Find hidden crystals:** they stay invisible until you walk right next to one. Your lantern pulses purple when one is close.
- **Avoid the robot:** a touch costs a life. Lose all 3 lives and you lose.
- **Beat the clock:** time left at the end of a level becomes bonus points.
- **Hints:** press H or tap Hint to reveal one hidden crystal.
- **Escape:** the exit opens once every crystal is found. Clear all 3 levels to win.
- **Pause:** P or Esc.

| Level | Crystals | Time | Hints | Robot guard |
|---|---|---|---|---|
| 1. The First Escape | 3 | 2:00 | 1 | Patrols a route, chases you if it spots you |
| 2. The Robot Chase | 5 | 3:00 | 2 | Faster, always hunts you (shortest path) |
| 3. The Final Escape | 10 | 5:00 | 3 | Fastest, predicts your route |

## Running it

The whole game is one file with no build step. Open `index.html` in any modern browser, or host it on any static site host such as GitHub Pages.

## How the robot AI works

The robot guard uses plain JavaScript rules and breadth-first search (BFS) path finding. No outside AI service is used.

- **Level 1:** walks a fixed patrol route back and forth. If it sees you in a straight line within 5 boxes, it chases you, then returns to its route.
- **Level 2:** takes the first step of the shortest path to you on every move.
- **Level 3:** if your last 3 moves were in the same direction, it aims up to 3 boxes ahead of you to cut you off. Otherwise it chases you directly.

Each level's maze is generated from a fixed seed, so the layout is the same every time. Crystal positions are random on every attempt.
