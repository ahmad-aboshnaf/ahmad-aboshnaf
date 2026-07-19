# Mechanical Power Engineer | Hydrogen & Energy Systems

M.Sc. candidate in **Hydrogen Technology** with a background in Mechanical Power Engineering and a growing specialization in computational fluid dynamics, hydrogen systems, and renewable energy.

I use engineering simulation and data-driven analysis to study fluid flow, gas mixing, pressure loss, and energy-system performance. My current work focuses on a CFD model of hydrogen-rich fuel–air mixing in a Micromix-inspired injector.

> Currently based in Germany and developing my Master's thesis in CFD and hydrogen technology.

## Technical Skills

| Area | Skills and tools |
| --- | --- |
| CFD and simulation | ANSYS Fluent, ANSYS Workbench, DesignModeler, Species Transport, RANS modelling, periodic-sector modelling, mesh-independence studies, mass-balance checks, contour and pathline post-processing |
| Hydrogen and energy | Hydrogen systems, gas mixing, pressure-drop calculations, hydrogen safety, renewable-energy systems, thermodynamics, fluid mechanics, P&ID and system design |
| Engineering design | SolidWorks, AutoCAD, geometry preparation and engineering calculations |
| Programming and visualization | Python, MATLAB, HTML, CSS, JavaScript, interactive engineering dashboards and scientific plotting |
| Data and workflow | Microsoft Excel, Git, GitHub, technical documentation, literature review and research-data analysis |

I also have practical exposure to wind-energy operation and maintenance through NREA and experience with engineering work related to renewable-energy and Micromix combustor systems.

## Current Master's Thesis Project

### CFD Investigation of Hydrogen-Rich Fuel–Air Mixing in a Micromix-Inspired Injector *(working title)*

This research develops and evaluates a non-reacting CFD model for fuel–air mixing using the baseline geometry reported by **Zheng et al.** The model includes both a full 360° geometry and a reduced 90° periodic sector for computational efficiency.

The present Fluent setup uses **Species Transport** for gas-phase mixing of a fuel stream containing **50% H₂ and 50% CO** with air. The study investigates whether the selected mesh can reproduce stable mixing and flow predictions before proceeding to validation and further parametric analysis.

#### Main objectives

- Reconstruct the Zheng et al. baseline geometry and boundary conditions.
- Develop a reliable periodic-sector CFD model.
- Evaluate mesh sensitivity using mixing, flow, and conservation indicators.
- Compare the CFD results with the reference study.
- Create reusable Python, MATLAB, and browser-based tools for interactive result visualization.

#### Mesh-independence dataset

| Mesh | Elements | Nodes | Minimum orthogonal quality | Maximum skewness | Pressure drop |
| --- | ---: | ---: | ---: | ---: | ---: |
| Coarse | 247,320 | 50,361 | 0.20166 | 0.79834 | 79.660 Pa |
| Medium | 467,250 | 93,182 | 0.20264 | 0.79736 | 89.587 Pa |
| Fine | 868,995 | 169,372 | 0.20029 | 0.79971 | 97.413 Pa |

The three grids are compared at downstream locations of **10, 25, 50, 125, and 199 mm** after injection using:

- normalized mixing non-uniformity, $N_s = \sigma_{H_2}/\overline{H_2}$;
- average hydrogen concentration;
- pressure drop;
- inlet–outlet mass balance; and
- percentage difference relative to the fine mesh.

The mesh decision is based on the combined behavior of these quantities, rather than element count alone.

#### Current status

- [x] Baseline geometry reconstruction
- [x] Coarse, medium, and fine mesh generation
- [x] Species-transport CFD simulations
- [x] Mesh-quality and mass-balance checks
- [x] Initial mesh-independence comparison
- [ ] Complete validation against Zheng et al.
- [ ] Finalize the selected mesh and sensitivity assessment
- [ ] Publish interactive Python, MATLAB, and HTML visualizations
- [ ] Perform the final parametric study and document the conclusions

#### Planned repository content

```text
.
├── data/                 # Processed CFD and reference data
├── python/               # Interactive Python dashboard
├── matlab/               # MATLAB visualization application
├── web/                  # HTML/CSS/JavaScript interface
├── figures/              # Mesh and CFD result figures
└── README.md
```

## Research Interests

- Hydrogen combustion and fuel systems
- CFD of reacting and non-reacting flows
- Hydrogen–air mixing and jet-in-crossflow behavior
- Micromix injector and combustor concepts
- Renewable-energy systems
- Engineering data visualization and reproducible research

## Languages

- Arabic — Native
- English — C1
- German — B2

## Contact

- LinkedIn: [Add your LinkedIn profile](https://www.linkedin.com/in/your-profile)
- Email: [your-email@example.com](mailto:your-email@example.com)

<!-- Replace the LinkedIn and email placeholders before publishing. -->

---

If you are interested in hydrogen systems, CFD, or renewable-energy research, feel free to connect or collaborate.
