# Malaria Epidemiological Metapopulation Model (Colombian Pacific)

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![SciPy](https://img.shields.io/badge/SciPy-ODE%20Simulation-0054A6.svg)

A two-patch **Ross-Macdonald** compartmental ordinary differential equation (ODE) model implemented in **Python** (`NumPy`, `SciPy`, `Matplotlib`) to study malaria transmission dynamics between urban centers and illegal-mining rural (`Bajamar`) communities in the Colombian Pacific (Chocó) under human migration flows.

---

## Context & Objective

Malaria remains a high-burden vector-borne disease in tropical regions of Colombia, particularly along the Pacific coast. Illegal gold mining creates standing-water breeding habitats for *Anopheles* mosquitoes while driving bidirectional human movement between urban centers and mining camps.

This project models how asymmetric migration rates between both patches affect infection prevalence in humans and mosquito vectors over a 650-day simulation horizon.

---

## Mathematical & Methodological Framework

The model extends the classical **Ross-Macdonald** vector-host framework across two coupled patches:

- **Rural / Mining Patch (`Bajamar`):** High vector density and exposure (`N_h = 54,908`, `N_m = 200,000`)
- **Urban Patch:** Lower exposure (`N_hu = 89,586`, `N_mu = 100,000`)

### State Compartments (9 Coupled ODEs)

- **Human compartments (per patch):** Susceptible (`S`, `Su`), Exposed (`E`, `Eu`), Infected (`I`, `Iu`)
- **Mosquito compartments (per patch):** Susceptible (`Sm`, `Smu`), Infected (`Im`, `Imu`)
- **Bidirectional Migration:** Urban → Mining (`τ`, scaled by migrating fraction `P`) and Mining → Urban (`η`)

The full mathematical derivation and stability analysis are documented in `report/Malaria_Bajamar (4).pdf` and implemented numerically in `code/Modelo_malaria.ipynb` using `scipy.integrate.odeint`.

---

## Key Qualitative Insights

- Increasing the urban-to-mining migration rate (`τ`) amplifies infection prevalence across both human and mosquito populations.
- Lowering the return migration rate (`η`) accelerates local infection growth within the high-exposure mining patch.
- Sensitivity runs highlight threshold transitions between endemic persistence and stabilization across coupled populations.

---

## Model Parameters

Parameters in `code/Modelo_malaria.ipynb` and the technical report (`report/Malaria_Bajamar (4).pdf`) are drawn from WHO/epidemiological literature and scenario assumptions:

| Symbol | Description | Notebook Value | Report Baseline | Source |
| --- | --- | --- | --- | --- |
| `β` | Human recovery rate | `0.42 d⁻¹` | `0.00017 d⁻¹` | WHO / Literature |
| `σ` | Exposed → Infected human progression rate | `0.558 d⁻¹` | `0.05 d⁻¹` | Literature |
| `c₁` | Rural/mining mosquito biting rate | `0.25 d⁻¹` | `0.46 d⁻¹` | Literature |
| `α₁` | Mosquito → human transmission probability (rural) | `0.3` | `0.022` | Literature |
| `b₁` / `b₂` | Human → mosquito transmission probability | `0.883` / `0.3` | `0.883` | Literature |
| `τ` | Migration rate: urban → mining | `0.7 d⁻¹` (`P = 0.15`) | `0.15 d⁻¹` | Scenario assumption |
| `η` | Migration rate: mining → urban | `0.15 d⁻¹` | `0.95 d⁻¹` | Scenario assumption |

See `report/Malaria_Bajamar (4).pdf` for full equations, literature citations, and parameter sensitivity plots.

---

## Repository Structure

```text
malaria-epidemiological-model/
├── code/
│   └── Modelo_malaria.ipynb         # Python ODE simulation & Matplotlib plots
├── report/
│   └── Malaria_Bajamar (4).pdf      # Mathematical formulation, parameters & analysis
└── README.md
```

---

## Quickstart (Python)

```bash
git clone https://github.com/GabrielSMurillo/malaria-epidemiological-model.git
cd malaria-epidemiological-model

python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib jupyter

jupyter notebook code/Modelo_malaria.ipynb
```

---

## Authors

- **Gabriel Santiago Murillo Barragán**
- **Hector J. Malpica Salcedo**
- **José F. Gómez Bonilla**

---

## Contact

**Gabriel Santiago Murillo Barragán** · AI & Data Engineer  
- Portfolio: [portfolio-gabriel-murillo.vercel.app](https://portfolio-gabriel-murillo.vercel.app)
- LinkedIn: [linkedin.com/in/gabriel-santiago-murillo01](https://www.linkedin.com/in/gabriel-santiago-murillo01/)
- GitHub: [github.com/GabrielSMurillo](https://github.com/GabrielSMurillo)
- Email: [santiagomurillob@gmail.com](mailto:santiagomurillob@gmail.com)
