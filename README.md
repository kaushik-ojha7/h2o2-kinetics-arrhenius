# Chemical Kinetics & Activation Energy (Ea) Analysis of H₂O₂ Decomposition

**Author:** Kaushik Ojha | B.Sc. Chemistry Major (1st Year), UM-DAE CEBS  
**Tools:** Python (`NumPy`, `SciPy`, `Matplotlib`), Google Colab

---

### Overview
This project automates the kinetic and thermodynamic analysis of the **catalytic decomposition of hydrogen peroxide** (`2 H₂O₂(aq) ⟶ 2 H₂O(l) + O₂(g)`) using permanganate (`KMnO₄`) redox titration datasets across four temperatures (`298 K – 328 K`).

### What the Script Does
1. **Stoichiometry Conversion:** Converts raw `KMnO₄` burette readings (mL) into molar concentrations `[H₂O₂]` using the 2:5 redox mole ratio.
2. **Reaction Order & Rate Constant (`k`):** Runs linear regression across Zero-, First-, and Second-Order integrated rate laws to identify the reaction order (`R² = 0.99998`), rate constant (`0.03902 min⁻¹`), and half-life (`17.76 min`).
3. **Arrhenius Activation Energy (`Ea`):** Plots `ln(k)` vs. `1/T` from `298 K` to `328 K` (`R² = 0.99999`) to derive an activation energy of **49.4 ± 0.08 kJ/mol**.

### Generated Plots
![First Order Kinetics Fit](first_order_fit_298K.png)
![Arrhenius Plot](arrhenius_ea_plot.png)

### Files in This Repository
* `H2O2_Kinetics_Analysis.ipynb`: Full Jupyter/Colab notebook with chemical derivations, Python code, plots, and experimental error notes.
