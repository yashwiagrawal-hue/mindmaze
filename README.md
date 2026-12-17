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
| 1. The First Escape | 3 | 2:00 | 1 | 0.52 s | Patrols a route; if it spots you, it races ahead to cut you off |
| 2. The Robot Chase | 5 | 3:00 | 2 | 0.32 s | Never trails you: takes its own route to head you off |
| 3. The Final Escape | 10 | 5:00 | 3 | 0.24 s | Fastest; reads where you are heading and ambushes you |

## Running it

The whole game is one file with no build step. Open `index.html` in any modern browser, or host it on any static site host such as GitHub Pages.

## How the robot AI works

The robot guard uses plain JavaScript rules and path finding (breadth-first search and a weighted shortest-path search). No outside AI service is used.

The robot never follows in your footsteps. Each time it moves, it:

1. Works out every box it can reach no later than you can. That area is its "territory".
2. Picks the box on the edge of its territory that is closest to you, preferring boxes in front of where you are heading.
3. Races there by its own route. The last 10 boxes you walked through are nearly off limits to it, so it comes round the other side of loops, heads you off at junctions and blocks the way out of dead ends.

Only when it is right next to you (2 boxes or less) does it lunge straight at you. With "Show robot thinking" on, the dotted line shows its route and the gold crosshair shows the spot where it plans to cut you off.

- **Level 1:** walks a fixed patrol route back and forth. If it sees you in a straight line within 5 boxes, it switches to intercepting you for a few moves, then returns to its patrol.
- **Level 2:** intercepts you all the time, and moves faster.
- **Level 3:** intercepts you all the time, moves fastest, and leans hardest on guessing where you are heading.

Each level's maze is generated from a fixed seed, so the layout is the same every time. Crystal positions are random on every attempt.
