# Dominic D'Aquin

Aerospace engineering student at Embry-Riddle Aeronautical University (B.S. Aerospace Engineering, Rocket Propulsion concentration). I build offline verification tools, numerical solvers, and simulation models for propulsion, orbital mechanics, and spacecraft attitude control.

My public repositories focus on reproducible engineering software in Python, MATLAB, and Simulink. Every repository ships with a headless run command, automated verification checks (conservation laws, analytic comparisons, dimensional checks, or cross-language mirrors), and generated figures.

Current focus: offline citation-grounded retrieval for engineering literature (`astrontrs-cli`), launch vehicle sizing, and cislunar astrodynamics.

## Featured Projects

| Repository | Focus | Stack |
|---|---|---|
| [astrontrs-cli](https://github.com/Dnic101/astrontrs-cli) | Offline-first scientific literature ingestion, PDF table extraction, SI dimensional unit verification via `pint`, and citation-grounded numerical lookup with abstention on unreported points | Python, SQLite FTS5 |
| [spacecraft-attitude-control](https://github.com/Dnic101/spacecraft-attitude-control) | 3-axis gravity-gradient attitude dynamics, Simulink models, and PD control design with root locus, step, disturbance rejection, and nonlinear vs linear verification | MATLAB, Simulink, Python |
| [orbital-mechanics-solvers](https://github.com/Dnic101/orbital-mechanics-solvers) | 3D two-body propagation, Earth-Moon CR3BP (L1 to L5), J2 secular drift, atmospheric drag decay, and original orbital element converters | MATLAB, Python |
| [rocket-performance-toolkit](https://github.com/Dnic101/rocket-performance-toolkit) | Custom RK4 gravity-turn ascent, multi-stage backward mass sizing with reuse trade-offs, and NASA CEA engine performance benchmarking | MATLAB, Python, NASA CEA |
| [lab-data-reduction](https://github.com/Dnic101/lab-data-reduction) | Experimental data reduction and RSS uncertainty propagation for rocket thrust curves, temperature sensors, falling-ball viscometry, and strain gages | Python, MATLAB |

## Technical Stack

Python (NumPy, SciPy, Matplotlib, pytest, pint, SQLite FTS5), MATLAB, Simulink, NASA CEA, Git, LaTeX

## Verification Approach

Every repository is paired with an independent check: citation-traceable fixtures and offline unit checks for `astrontrs-cli`, conserved invariants (specific energy, angular momentum, Jacobi constant), closed-form analytic rates (J2 secular drift, pole-placement targets), or a cross-language Python mirror that runs headless without proprietary licenses.

## Links

- LinkedIn: [linkedin.com/in/dominic-daquin](https://www.linkedin.com/in/dominic-daquin)
