These systems involve solving for the snapshots of the spatiotemporal dynamics of a Brian's Brain CA [[7,8]](#7) and its extensions [[9,10]](#9).

## Usage
Import the package by running  `import BriansBrain as BB`. The `duration` specifies the number of snapshots to be recorded. To view and save the animation as GIF, use `BB.animateGOL(soln, out='animBB.gif')`. This will save a local file 'animBB.gif'.
The discrete states are as follows:
- Black: "Q", quiescent or inactive
- Khaki: "F", firing or active
- RebeccaPurple: "R", refractory

## A) Original Brian's Brain Rules
Use `BB.solveBB(L=, duration=, dq=,df=)` to obtain the `duration` number of snapshots. 
The CA is set in a lattice size `L` and initialized with states from a distribution with state density "Q":`dq`, "F":`df`, and "R":`1-dq-df`.

## B) Lattice and Neighborhood Boundary Conditions
Use `BB.solveBB(L=, duration=, dq=,df=, lattice=,neighborhood=,totalistic=,r=)`. <br>
Allowed lattice boundaries are `'toroidal'` and `'spherical'`. <br>
Allowed neighborhood boundaries are `'Moore'` and `'vonNeumann'`. <br>
Allowed totalistic rules are `'inner'` and `'outer'`. <br>
*Currently, the radius of neighborhood `r` is not implemented.*

## C) Firing Condition
Use `BB.solveBB(L=, duration=, dq=,df=, Lambda=,firingRule=)`.
The firing condition specifies how "Q" will transition into "F".
For example, if `Lambda=4, firingRule='<='`, then "Q"->"F" if $\Lambda \leq \lambda$, where $\Lambda$: total "F" neighbors of "Q". <br>
Allowed firing rules are `'='`, `'>'`, `'<'`, `'>='`, `'<='`.

## D) Refractory Condition
Use `BB.solveBB(L=, duration=, dq=,df=, tRefrac=)`.
The refractory condition specifies how "R" will transition into "Q".
A neuron in "R" will stay "R" for `tRefrac` timesteps.

## Test Cases
Run `main.py` to test the following: <br>
A) Original Brian's Brain: `soln=BB.solveBB()`. <br>
B) Toroidal, inner-totalistic, von Neumann BB: `soln=BB.solveBB(neighborhood='vonNeumann',totalistic='inner')`. <br>
C) Firing condition $\Lambda <= 4$: `soln=BB.solveBB(Lambda=4, firingRule='<=')`. <br>
D) Refractory period of 2 timesteps : `soln=BB.solveBB(tRefrac=2)`.

## References

7. <a name="7"></a>Resnick, Mitchel; Silverman, Brian (1996-02-04). "Exploring Emergence: The Brain Rules". Exploring Emergence. MIT Media Laboratory, Lifelong Kindergarten Group. Retrieved 2008-12-15.
8. <a name="8"></a>Hawick, K. A., and C. J. Scogings. "Cycles, transients, and complexity in the game of death spatial automaton." Proc. International Conference on Scientific Computing (CSC’11). CSREA, 2011.
9. <a name="9"></a>Ramos, Reinier Xander A., Jacqueline C. Dominguez, and Johnrob Y. Bantang. "Young and Aged Neuronal Tissue Dynamics With a Simplified Neuronal Patch Cellular Automata Model." Frontiers in Neuroinformatics 15 (2022): 763560.
10. <a name="10"></a>RXA Ramos and JY Bantang, Steady-state spiking behaviors of neuronal patch model based on an extension of Brian’s brain cellular automata, Proceedings of the Samahang Pisika ng Pilipinas 42, SPP-2024-2B-01 (2024). URL: https://proceedings.spp-online.org/article/view/SPP-2024-2B-01.

