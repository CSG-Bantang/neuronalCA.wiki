These systems involve solving for the snapshots of the spatiotemporal dynamics of a Game of Life CA  [[6,7]](#6).

## Usage
Import the package by running  `import GameOfLife as GOL`. The `duration` specifies the number of snapshots to be recorded. To view and save the animation as GIF, use `GOL.animateGOL(soln, out='anim.gif')`. This will save a local file 'anim.gif'. White cells are "Alive" and black cells indicate "Dead".

## A) Random Initial State
Use `GOL.solveGOL(system=0, L=, p=, duration=)` to obtain the `duration` number of snapshots. The CA is set in a lattice size `L` and initialized with states from a uniform random distribution with state density "Alive":`p` and "Dead":`1-p`.

## B) Still-Lifes
These are GOL patterns that does not change over time [[6]](#6). Specify `system` as the number to observe the following: <br>
1: Block <br>
2: Beehive <br>
3: Loaf <br>
4: Boat <br>
5: Tub

## C) Oscillators
These are GOL patterns that returns to the initial state after finite number of timesteps [[6]](#6). Specify `system` as the number to observe the following: <br>
6: Blinker (period 2) <br>
7: Toad (period 3) <br>
8: Beacon (period 2) <br>
9: Pulsar (period 3) <br>
10: Pentadecathlon (period 15)

## D) Creepers and Spaceships
These are GOL patterns that continuously creeps or glides across the lattice [[6]](#6). Specify `system` as the number to observe the following: <br>
11: Glider <br>
12: Lightweight spaceship (LWSS) <br>
13: Middleweight spaceship (MWSS) <br>
14: Heavyweight spaceship (HWSS) <br>

## E) Methuselahs
These are GOL patterns that takes long periods to stabilize to other patterns. [[7]](#7). Specify `system` as the number to observe the following: <br>
15: R-pentomino (1103 timesteps) <br>
16: Die Hard (130 timesteps) <br>
17: Acorn (5206 timesteps) <br>

## Test Cases
Run `main.py` to test the following: <br>
A) Random initial state: `soln=GOL.solveGOL(system=0, L=50, p=0.5, duration=30)`.<br>
B) Glider : `GOL.solveGOL(system=11, duration=30)`.

## References

6. <a name="6"></a>Gardner, Martin. "Mathematical games-The fantastic combinations of John Conway’s new solitaire game, Life, 1970." _Scientific American, October_: 120-123.
7. <a name="7"></a>“Conway’s Game of Life.” _Wikipedia_, Wikimedia Foundation, 16 Sept. 2024, en.wikipedia.org/wiki/Conway%27s_Game_of_Life.