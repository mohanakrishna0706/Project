README — Isothermal Reactor Comparison Simulator (reactor.py)

Project Title

Isothermal Reactor Comparison: PFR vs. CSTR Conversion Analysis

Overview

This Python script simulates and compares the performance of two ideal continuous reactor types — Plug Flow Reactor (PFR) and Continuous Stirred Tank Reactor (CSTR) — for a single, isothermal, second-order irreversible reaction of the form:

A \rightarrow \text{products}, \qquad -r_A = k\,C_A^2

The simulation computes the conversion ($X$) as a function of reactor volume ($V$) for both reactors and plots them on a single graph for direct comparison.

Purpose (Chemical Engineering Context)

This tool is intended for:

· Reactor design coursework – visualizing how PFR vs. CSTR volumes compare for a given conversion target.
· Process engineering studies – demonstrating that at the same conversion, a CSTR requires a larger volume than a PFR for positive-order kinetics (a well-known result).
· Educational demonstrations – helping students understand the design equations for ideal reactors.

Governing Equations

PFR Design Equation (second-order kinetics)

\frac{dX}{dV} = \frac{k\,C_{A0}}{v_0}\,(1 - X)^2

Integrated numerically using SciPy's solve_ivp.

CSTR Design Equation (second-order kinetics)

V = \frac{v_0}{k\,C_{A0}} \cdot \frac{X}{(1 - X)^2}

Computed analytically.

Dependencies

Library Purpose
numpy Numerical arrays
scipy (solve_ivp) ODE integration for the PFR
matplotlib Plotting the comparison

Install with:

```bash
pip install numpy scipy matplotlib
```

How to Use

1. Run the script from a terminal or IDE:
   ```bash
   python reactor.py
   ```
2. When prompted, enter the required parameters in order:

Prompt Symbol Units Description
Enter the rate constant k L / (mol·min) Second-order rate constant
Enter the initial concentration C_A0 mol / L Feed concentration of A
Enter the volumetric flow rate v_0 L / min Volumetric feed rate
Enter the reactor volume V_max L Maximum volume to simulate

3. A plot window will open showing:
   · Red solid line → PFR conversion vs. volume
   · Blue dashed line → CSTR conversion vs. volume

Expected Output

A single plot with:

· X-axis: Reactor volume, $V$ [L] (0 → V_max)
· Y-axis: Conversion, $X$ (0 → 1.0)
· Title: "Isothermal Reactor Comparison: Conversion vs Volume"

For $n = 2$ (second-order kinetics), the CSTR curve will lie to the right of the PFR curve, confirming that a larger CSTR volume is required to achieve the same conversion.




Model Assumptions & Limitations

· Isothermal operation (no energy balance solved).
· Ideal flow: perfect mixing (CSTR) or no axial dispersion (PFR).
· Constant density / constant volumetric flow rate.
· Irreversible, second-order kinetics with a single reactant.
· No pressure drop, no mass-transfer limitations.
· Rate constant k is assumed constant with respect to conversion (temperature fixed).

Possible Extensions

· Add a first-order (−r_A = kC_A) or n-th order (−r_A = kC_A^n) option.
· Include an energy balance for non-isothermal operation.
· Support multiple reactions in series (A → B → C).
· Add a cost analysis comparing PFR vs. CSTR economics.
· Save the plot to a file (plt.savefig("comparison.png", dpi=300)).

File Structure

```
reactor.py
└── Main script
    ├── Parameter input (k, C_A0, v_0, V_max)
    ├── pfr_eq()          – PFR ODE definition
    ├── solve_ivp()       – PFR integration
    ├── CSTR algebra      – Analytical volume vs. conversion
    └── Matplotlib plot   – Comparison figure
```

Author & Course Information
 Name : MOHANAKRISHNA L
 Roll Number : 2024303519
This script was developed as part of a Chemical Engineering Reaction Engineering project.
