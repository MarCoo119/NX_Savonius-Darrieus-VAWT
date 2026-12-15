# NX_Savonius-Darrieus-VAWT

Designed a hybrid Savonius–Darrieus vertical-axis wind turbine (VAWT) combining a modified-bucket Savonius inner rotor with two straight H-type Darrieus outer blades (500 mm overall height) in Siemens NX, and conducted 3D transient fixed-rotor (TSR = 0) CFD analysis in Ansys Fluent at 5 m/s.

# Savonius–Darrieus Hybrid Wind Turbine  
### CAD & CFD Research Project

📌 **Project Overview**

This repository covers the 3D CAD design, watertight polyhedral meshing, and transient CFD investigation of a hybrid Savonius–Darrieus vertical-axis wind turbine modeled in Siemens NX and simulated in Ansys Fluent. Guided by published literature on modified Savonius curvature and H-type Darrieus hybrids, the rotor pairs drag-based starting torque with lift-based operating efficiency for low wind-speed applications (3–7 m/s).

The assembly integrates a modified-bucket Savonius core and two straight H-type Darrieus blades on a shared vertical shaft, with initial fixed-rotor (TSR = 0) transient flow and static torque results established as a foundation for rotating sliding-mesh simulations.

---

🛠️ **Tools & Software Used**

- **CAD Software:** Siemens NX (500 mm hybrid rotor solid modeling and assembly)
- **CFD & Meshing Software:** Ansys Fluent & Ansys Fluent Meshing (Watertight Geometry workflow)
- **Turbulence & Solver Setup:** 3D transient pressure-based Navier–Stokes (SIMPLE) with Realizable k–ε model and standard wall functions
- **Reference Base:** Literature studies on modified Savonius profiles and Darrieus-blade orientation (Rizk & Nasr, 2023; Ibadi et al., 2021)
- **File Format:** `.prt` (Siemens NX part files) and Fluent mesh/case/post-processing outputs

---

⚙️ **Key Features**

- Modified-bucket Savonius inner rotor paired with two straight H-type Darrieus outer blades on a common vertical shaft (500 mm height)
- Watertight polyhedral volume mesh (800,138 cells across 9 cell zones; min orthogonal quality 0.05; 1.2 growth rate with smooth-transition boundary layers)
- 3D transient fixed-rotor (TSR = 0) simulation at 5 m/s air inlet over 0.32 s (60 steps: Δt = 1 ms, 5 ms, and 10 ms)
- Flow-field and torque-split post-processing (particle pathlines, velocity up to 7.16 m/s, static pressure from −38.9 Pa to +20.4 Pa, and component torque coefficients)
- Baseline check against literature benchmarks and upcoming rotating sliding-mesh TSR sweeps

---

🎯 **Applications**

- Small-scale, low wind-speed distributed energy research (3–7 m/s, such as urban rooftops and campuses)
- Hybrid VAWT self-starting torque and rotor–rotor interaction studies
- Aerodynamic CFD workflow development (watertight polyhedral meshing and transient RANS)
- CAD and simulation engineering portfolio

---

🚀 **Project Status**

Fixed-rotor (TSR = 0) transient CFD at 5 m/s is complete, showing net starting torque (Cm ≈ +0.161 over the last 10 steps, driven by the Savonius rotor at +0.186 against slight Darrieus resistance at −0.026). Next stages include rotating sliding-mesh TSR sweeps and single-rotor (Savonius-only / Darrieus-only) comparisons to evaluate operating Cp directly.

---

📚 **Learning Outcomes**

- Hybrid drag/lift VAWT geometry design in Siemens NX
- Watertight polyhedral meshing and local sizing refinement in Ansys Fluent Meshing
- Transient Realizable k–ε setup, time-step progression, and residual convergence tracking
- Interpreting velocity/pressure contours, pathlines, and static torque split across rotor components


# Model Overview

<img width="1315" height="736" alt="Snapshot of the dashboard" src="https://github.com/MarCoo119/NX_Savonius-Darrieus-VAWT/blob/main/SD_Wind%20Turbine.png">

