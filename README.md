# OpenFOAM Incompressible Workspace: Case Templates

This repository contains modular, highly commented configuration templates designed for simulating fluids through custom CAD setups using OpenFOAM-2106. 

## Repository Architecture

```text
openfoam/
├── .gitignore               # Filters massive mesh & time step text arrays
├── README.md                # Mathematical and operational blueprint
└── templates/
    ├── icoFoam/             # Transient (time-dependent), laminar flow setups
    │   └── 0/
    │       ├── p            # Kinematic pressure fields [m²/s²]
    │       └── U            # Velocity vector fields [m/s]
    └── simpleFoam/          # Steady-state, turbulent flow setups
        └── 0/
            ├── p
            └── U
```

---

## Technical Specifications & Math Foundation

Both solvers assume constant density ($\rho = \text{constant}$), which simplifies the Navier-Stokes expressions into linear variants.

### 1. Conservation of Mass (Continuity Equation)
Incompressible fluid tracking forces the divergence of the velocity vector field $\mathbf{U}$ to zero:

$$\nabla \cdot \mathbf{U} = 0$$

*   **Physical Meaning:** The volume entering a grid cell must exactly equal the volume leaving it. No fluid can expand or squash.

### 2. Conservation of Momentum
Fluid movement through channels is driven by:

$$\frac{\partial \mathbf{U}}{\partial t} + \nabla \cdot (\mathbf{U} \mathbf{U}) = -\nabla p_k + \nu \nabla^2 \mathbf{U}$$

Where:
*   $\mathbf{U}$: Velocity vector field $[m/s]$
*   $t$: Time parameter $[s]$ (For steady-state `simpleFoam`, the temporal derivative $\frac{\partial \mathbf{U}}{\partial t}$ drops out).
*   $p_k$: Kinematic pressure $[m^2/s^2]$. Calculated as physical pressure divided by density ($p_k = \frac{p}{\rho}$).
*   $\nu$: Kinematic fluid viscosity coefficient $[m^2/s]$.

---

## Tweak Guide for New Projects

When adapting these files for your next engineering model:

1.  **Flow Velocities (`0/U`):** Edit the `inlet` block's `value uniform (X Y Z);` line to set your incoming fluid direction and speed in meters per second.
2.  **Wall Friction:** The `pipe` patch is hardcoded to `noSlip` to capture boundary layers. Ensure your `snappyHexMeshDict` output geometry name matches this patch label exactly.
3.  **Pressure Reference (`0/p`):** The `outlet` is hardcoded to `fixedValue; value uniform 0;`. This behaves like venting into an open ambient environment and serves as the baseline reference drop marker.
