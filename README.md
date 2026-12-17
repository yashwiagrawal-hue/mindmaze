# MindMaze: The Great Escape

A three-level arcade maze game set in a torch-lit lost temple. Find the hidden crystals, dodge the robot guard, and escape through the ancient gate before time runs out.

## How to play

- **Move:** arrow keys or WASD, one box per press. On phones, swipe anywhere on the screen (up, down, left or right): one swipe moves one box. The phone layout fits the whole game on one screen, upright or sideways.
- **Find hidden crystals:** they stay invisible until you walk right next to one. Your lantern pulses purple when one is close.
- **Avoid the robot:** a touch costs a life. Lose all 3 lives and you lose.
- **Beat the clock:** time left at the end of a level becomes bonus points.
- **Hints:** press H or tap Hint to reveal one hidden crystal.
- **Escape:** the exit opens once every crystal is found. Clear all 3 levels to win.
- **Pause:** P or Esc.

| Level | Crystals | Time | Hints | Robot moves every | Robot guard |
|---|---|---|---|---|---|
| 1. The First Escape | 3 | 2:00 | 1 | 0.52 s | Patrols a route, hunts you by its own route if it spots you |
| 2. The Robot Chase | 5 | 3:00 | 2 | 0.32 s | Flanks you and cuts you off at junctions |
| 3. The Final Escape | 10 | 5:00 | 3 | 0.24 s | Plans further ahead to trap you |

## Running it

The whole game is one file with no build step. Open `index.html` in any modern browser, or host it on any static site host such as GitHub Pages.

## How the robot AI works

The robot guard uses plain JavaScript rules and path finding (breadth-first search and a weighted shortest-path search). No outside AI service is used.

The robot never simply follows in your footsteps. The last 8 boxes you walked through cost it extra, so it prefers its own route, coming round the other side of a loop to trap you. When it is within 2 boxes of you, it goes straight for you.

- **Level 1:** walks a fixed patrol route back and forth. If it sees you in a straight line within 5 boxes, it hunts you by its own route, then returns to its patrol.
- **Level 2:** hunts you all the time. It also looks up to 3 boxes ahead in the direction you are moving, to the next junction. If it can reach that spot about as fast as it can reach you, it heads there to cut you off.
- **Level 3:** the same, but it looks up to 6 boxes ahead and moves fastest.

Each level's maze is generated from a fixed seed, so the layout is the same every time. Crystal positions are random on every attempt.
