These systems involve solving logistic equation given by $x_{t+1} = r x_{t} (1-x{t})$, where
$r$ is the growth rate and $x_{t}$ is the state of the LM system at time $t$  [[4]](#4).

## Usage
Import the package by running  `import LogisticMap as LM`. 

## A) Steady-state x(t)
Use `LM.solveLM(r=,x0=, ti=, tf=, dt=)` to obtain steady-state values over time. Provide the growth rate `r`, where $r \in [0,4]$. Provide initial state `x0` of the system where $x_{0} \in [0,1]$. LM systems are highly stable within these range of values. For the duration, provide initial time `ti`, final time `tf` and timestep `dt`.

## B) Return Map (or Input-Output Map)
Use `LM.logisticReturnMap(r)` to obtain the return map ($x_{t+1}$ vs $x_{t}$) of the logistic equation. Provide the growth rate `r`, where $r \in [0,4]$. LM systems are highly stable within these range of values.

## C) Logistic Cellular Automata (Logistic CA)
Use `LM.solveLCA(rate=, L=, duration=, init=, **kwargs)` to obtain snapshots for a CA given a logistic map of growth rate `rate` as a rule.
The CA is set in a lattice size `L` and initialized with states from a distribution given by `init`.
If `init='uniform'`, then the CA is initialized with from uniform random distribution from [0,1].
If `init='beta', then the CA is initialized with from a beta distribution with shape parameters `a=, b=`. 
Alternatively, the shape of beta can be specified by `mu=, nu=` to change the mean value $\mu$ with a precision $\nu$.
Note: In Bayes theorem, $\nu$ is referred as the sample size.

## Test Cases
Run `main.py` to test the following: <br>
A) Steady-state: `x, t = LM.solveLM(r, x0, ti=0, tf=50, dt=1)`, compare with varying `r` and `x0`, $r=[0,1,2,3,4]$ and $x_0=[0.25, 0.5, 0.9]$. <br>
B) Return map: `x, y = LM.logisticReturnMap(r)`, compare with varying `r`, $r=[0,1,2,3,4]$.


## References

4. <a name="4"></a>Tsuchiya, Takashi and Yamagishi, Daisuke. "The Complete Bifurcation Diagram for the Logistic Map" Zeitschrift für Naturforschung A, vol. 52, no. 6-7, 1997, pp. 513-516. https://doi.org/10.1515/zna-1997-6-708.