These systems involve solving for the snapshots of the spatiotemporal dynamics of a Brian's Brain CA  [[7,8]](#7).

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
Available lattice boundaries are `'toroidal'` and `'spherical'`. <br>
Available neighborhood boundaries are `'Moore'` and `'vonNeumann'`. <br>
Available totalistic rules are `'inner'` and `'outer'`. <br>
*Currently, the radius of neighborhood `r` is not implemented.*

## C) Firing Condition
Use `BB.solveBB(L=, duration=, dq=,df=, Lambda=,firingRule=)`.
The firing condition specifies how "Q" will transition into "F".
For example, if `Lambda=4,firingRule='<='`, then "Q"->"F" if $\rm{total F neighbors of Q} \leq \lambda$.


## Test Cases
Run `main.py` to test the following: <br>
A) Random initial state: `soln=GOL.solveGOL(system=0, L=50, p=0.5, duration=30)`.<br>
B) Glider : `GOL.solveGOL(system=11, duration=30)`.

## References

7. <a name="7"></a>Resnick, Mitchel; Silverman, Brian (1996-02-04). "Exploring Emergence: The Brain Rules". Exploring Emergence. MIT Media Laboratory, Lifelong Kindergarten Group. Retrieved 2008-12-15.
8. <a name="8"></a>Hawick, K. A., and C. J. Scogings. "Cycles, transients, and complexity in the game of death spatial automaton." Proc. International Conference on Scientific Computing (CSC’11). CSREA, 2011.
