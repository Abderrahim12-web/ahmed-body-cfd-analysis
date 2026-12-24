# Ahmed Body CFD Analysis (30° Slant Angle)

CFD study of the airflow around the standard Ahmed body with a 30° rear slant, using ANSYS Fluent.

## Objectives
- Study Ahmed body aerodynamics
- Analyse velocity and pressure distributions
- Understand flow separation and wake formation
- Evaluate aerodynamic drag

## Simulation Setup

| Parameter | Value |
|---|---|
| Slant angle | 30° |
| Turbulence model | k-ω SST |
| Inlet velocity | 60 m/s |
| Air density | 1.225 kg/m³ |
| Dynamic viscosity | 1.7894 × 10⁻⁵ kg/(m·s) |
| Reference area | 0.112032 m² |
| Reference length | 1.044 m |
| Reynolds number (based on body length) | 4.29 × 10⁶ |

## Results

| Source | Drag coefficient (C_D) |
|---|---|
| This work (CFD) | 0.356 |
| Ahmed et al. (1984), experiment | 0.378 |

The simulated drag coefficient is about 5.8% lower than the experimental value.

## Repository Contents
- `Geometry/`: Ahmed body geometry
- `Pressure_Contours/`: static pressure contours
- `Velocity_Contours/`: velocity contours
- `Streamlines/`: velocity streamlines
- `Convergence_Plots/`: lift, drag and residual plots

## Reference
Ahmed, S. R., Ramm, G., & Faltin, G. (1984). *Some Salient Features of the Time-Averaged Ground Vehicle Wake*. SAE Technical Paper 840300. https://doi.org/10.4271/840300
