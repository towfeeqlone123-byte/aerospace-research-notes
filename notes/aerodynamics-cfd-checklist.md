# Aerodynamics & CFD Pre-Simulation Checklist

A structured verification workflow for 3D CAD preparation, mesh quality review, and boundary-condition setup in aerodynamic and fluid-flow studies (SolidWorks, CREO, Fusion 360, AutoCAD, ANSYS).

---

## 1. Geometry & CAD Preparation
- [ ] Watertight solid or fluid volume extracted with no naked edges, self-intersections, or unintended gaps.
- [ ] Non-aerodynamic fasteners, fillets, and minor cosmetic features defeatured to prevent local mesh distortion.
- [ ] Reference dimensions ($S_{\text{ref}}$, chord length $c$, characteristic diameter) and coordinate axes aligned consistently with flow direction.

## 2. Domain & Boundary Conditions
- [ ] Far-field boundaries placed sufficiently far from the body to avoid blockage or wake reflection effects.
- [ ] Inlet velocity/Mach number, static pressure, temperature, and turbulence intensity match the target operating regime.
- [ ] Wall conditions (no-slip, symmetry planes, moving-wall/ground effect where applicable) verified against physical setup.

## 3. Mesh & Solver Verification
- [ ] Boundary-layer prism inflation layers sized to match the chosen wall treatment ($y^+$ target) and turbulence model.
- [ ] Wake and high-gradient regions (leading/trailing edges, separation zones) refined locally.
- [ ] Grid-independence check performed across coarse, medium, and fine meshes before reporting $C_L$, $C_D$, or pressure distributions.
- [ ] Residual convergence and integrated force/mass-flux monitor stability confirmed.
