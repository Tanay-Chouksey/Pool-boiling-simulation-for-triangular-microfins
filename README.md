# Pool-boiling-simulation-for-triangular-microfins
A numerical study evaluating nucleate pool boiling heat transfer performance on plain versus microfined enhanced surfaces using multiphase CFD simulations.
---
##  Project Overview

Pool boiling is an extremely effective phase-change heat transfer mechanism used in high-heat-flux cooling. This project evaluates how **microfined surface structures** (e.g., micro-channels or micro-pin-fins) increase active nucleation site density and enhance the Heat Transfer Coefficient (HTC) compared to a standard **plain flat surface**.

---

##  Computational Setup & Physics

* **Solver:** ANSYS Fluent / OpenFOAM / COMSOL
* **Multiphase Model:** Volume of Fluid (VOF) with Sharp Interface Modeling
* **Phase Change Model:** Lee Model / Resistance-based Mass Transfer
* **Surface Tension:** Continuum Surface Force (CSF) Model
* **Working Fluid:** Water (at saturation temperature)
* **Contact Angle:** $\theta = 45^\circ$ (Static/Dynamic Wall Adhesion)

---

##  Governing Physics

Phase change rate driven by thermal driving force:

$$\dot{m}_{v \rightarrow l} = \beta \cdot \frac{\alpha \rho_v (T - T_{\text{sat}})}{T_{\text{sat}}}$$

The Boiling Heat Transfer Coefficient ($h$) is evaluated using:

$$h = \frac{q''}{T_{\text{wall}} - T_{\text{sat}}}$$

Where:
* $q''$ = Wall heat flux ($\text{W/m}^2$)
* $T_{\text{wall}}$ = Heated surface temperature ($\text{K}$)
* $T_{\text{sat}}$ = Saturation temperature of the fluid ($\text{K}$)

---
