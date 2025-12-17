[README.md](https://github.com/user-attachments/files/24217301/README.md)
# TME pH Control Model

## Overview
This repository contains code and data supporting a **multiscale computational framework for pH-responsive control of tumor–immune dynamics**. The model integrates tumor growth, immune responses, extracellular acidity, and engineered alkalinization strategies within a unified mathematical framework.

The work treats tumor acidity not as a passive metabolic byproduct, but as an **active dynamical variable** that suppresses immune function and simultaneously serves as a control signal for engineered therapeutic responses.

This repository accompanies a manuscript submitted for publication.

---

## Scientific Background
Solid tumors exhibit a characteristically acidic microenvironment (pH ~6.0–6.8) that promotes tumor progression and suppresses antitumor immunity. While pH-targeting strategies have shown promise, their design has largely relied on empirical approaches.

This framework provides **predictive, quantitative design principles** for pH-responsive therapeutic systems by explicitly modeling:
- Tumor growth dynamics  
- Effector T-cell suppression and activation  
- Extracellular proton production and diffusion  
- Engineered alkalinization strategies  
- Energetic and metabolic constraints on therapeutic expression  

---

## Model Structure
The framework combines multiple modeling scales:

- **Ordinary Differential Equations (ODEs)**
  - Tumor cells  
  - Effector T-cells  
  - Engineered therapeutic vectors  
  - Alkalinizing enzymes and cytokines  

- **Reaction–Diffusion Dynamics (PDEs)**
  - Spatial acidity fields within tumor tissue  
  - Localization and specificity of therapeutic activation  

- **Energetic Constraints**
  - Metabolic burden of substrate-dependent (urease-based) alkalinization  
  - Comparison with substrate-independent bicarbonate-based systems  

Analyses include:
- Steady-state and stability analysis  
- Bifurcation analysis  
- Phase-space exploration  
- Parameter sensitivity analysis  
- Spatial simulations  

---

## Repository Contents
```
├── src/            # Python source code for simulations and analyses
├── data/           # Raw and processed simulation output
├── figures/        # Reproducible figure-generation scripts and outputs
├── notebooks/      # Optional Jupyter notebooks for exploration
├── README.md       # This file
└── LICENSE         # MIT License
```

---

## Key Findings
- Tumor control is governed by **critical dynamical transitions** driven by acidity-mediated immune suppression and delayed alkalinization activation.
- Substrate-independent bicarbonate-based alkalinization is energetically favorable and scalable compared to urease-based systems.
- A small set of **dimensionless control parameters** defines regimes of tumor persistence, bistability, and clearance.
- Spatial modeling demonstrates **tumor-specific activation** of pH-responsive therapies, minimizing off-target effects.

---

## Reproducibility
All simulations were performed using Python-based numerical solvers with parameter uncertainty handled via Monte Carlo and Latin hypercube sampling. The code is structured to allow:
- Reproduction of all manuscript figures  
- Exploration of alternative parameter regimes  
- Extension to other pH-responsive therapeutic platforms  

---

## Data and Code Availability
Simulation data and archived releases of this repository are available via **Zenodo** and linked using persistent DOIs to ensure reproducibility and citation stability.

---

## Intended Use
This repository is intended for:
- Researchers in **biophysics, systems biology, computational oncology, and synthetic biology**
- Developers of **pH-responsive or microenvironment-targeted therapies**
- Educational and research use in mathematical oncology and immunology  

The framework is **generalizable** and not tied to a specific experimental platform.

---

## Citation
If you use this code or framework in your work, please cite the associated manuscript and Zenodo record.

Citation details will be updated upon publication.

---

## License
This project is released under the **MIT License**.  
See the `LICENSE` file for details.

---

## Contact
**Enrique Rosario Aloma, DPM, PhD**  
Associate Academic Dean  
Assistant Professor of Immunology and Microbiology  
Barry University, Miami, Florida, USA  
Email: erosarioaloma@barry.edu  
ORCID: 0000-0003-3069-1124
