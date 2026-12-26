# Dominic D'Aquin

Aerospace engineering student at Embry-Riddle Aeronautical University (B.S. Aerospace Engineering, Rocket Propulsion concentration). I build numerical solvers, simulation models, and offline verification tools for orbital mechanics, spacecraft attitude control, and rocket propulsion.

My public repositories collect original MATLAB, Simulink, and Python code from coursework and independent projects. Every repository ships with a headless run command, independent verification checks (conservation laws, analytic comparisons, or cross-language mirrors), and generated figures.

Current interests: launch vehicle sizing, cislunar logistics, and offline AI tooling for aerospace engineering literature.

## Featured Projects

| Repository | Focus | Stack |
|---|---|---|
| [spacecraft-attitude-control](https://github.com/Dnic101/spacecraft-attitude-control) | 3-axis gravity-gradient attitude dynamics, Simulink models, and PD control design with root locus, step, disturbance rejection, and nonlinear vs linear verification | MATLAB, Simulink, Python |
| [orbital-mechanics-solvers](https://github.com/Dnic101/orbital-mechanics-solvers) | 3D two-body propagation, Earth-Moon CR3BP (L1 to L5), J2 secular drift, atmospheric drag decay, and orbital element conversions | MATLAB, Python |
| [astrontrs-cli](https://github.com/Dnic101/astrontrs-cli) | Offline-first scientific literature ingestion, PDF table extraction, SI dimensional unit verification via `pint`, and traceable evidence lookup | Python, SQLite FTS5 |
| [rocket-performance-toolkit](https://github.com/Dnic101/rocket-performance-toolkit) | Custom RK4 gravity-turn ascent, multi-stage backward mass sizing with reuse trade-offs, and NASA CEA engine performance benchmarking | MATLAB, Python, NASA CEA |
| [lab-data-reduction](https://github.com/Dnic101/lab-data-reduction) | Experimental data reduction and RSS uncertainty propagation for rocket thrust curves, temperature sensors, falling-ball viscometry, and strain gages | Python, MATLAB |

## Technical Stack

MATLAB, Simulink, Python (NumPy, SciPy, Matplotlib, pytest), NASA CEA, SQLite, Git, LaTeX

## Verification Approach

Every solver is paired with an independent check: conserved invariants (specific energy, angular momentum, Jacobi constant), closed-form analytic rates (J2 secular drift, pole-placement targets), or a cross-language Python mirror that runs headless without proprietary licenses.

## Links

- LinkedIn: [linkedin.com/in/dominic-daquin](https://www.linkedin.com/in/dominic-daquin)
