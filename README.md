# A Network Hawkes-Branching Model for Andes Virus Transmission Aboard the MV Hondius

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

This repository contains the full computational pipeline for the study of the **Andes Virus (ANDV)** outbreak aboard the **MV Hondius** (March–May 2026). The project implements a multi-stage modeling approach combining **Bayesian Inference**, **Stochastic Network Simulations**, and **Global Sensitivity Analysis** to understand and control hantavirus transmission in confined environments.

## 🚢 Context
In early 2026, an outbreak of Andes Virus occurred on the MV Hondius during a voyage from Patagonia. With a closed population of $N=147$ and 12 reported cases, this outbreak provides a rare opportunity to study human-to-human hantavirus transmission through the lens of network theory and self-exciting point processes.

## 🧬 Methodology
The analysis is structured into 8 computational blocks:
1. **Bayesian Calibration:** Using NUTS/MCMC (NumPyro/JAX) to infer $R_0$, overdispersion ($k$), and latent exposures ($|E_0|$).
2. **Network Simulation:** 10,000 Monte Carlo trajectories simulating a stochastic Hawkes process on a cabin-pair contact network.
3. **Extinction Theory:** Analytical calculation of the branching process fixed-point to determine major outbreak risks.
4. **Intervention Analysis:** Evaluating the impact of isolation delays ($\delta$) and PPE effectiveness ($\varepsilon$).
5. **Tree Reconstruction:** Applying the Wallinga-Teunis algorithm to real case data to map probable transmission links.
6. **Global Risk Mapping:** Geospatial analysis of exportation risks to the 23 home countries of passengers.
7. **Bayesian Nowcasting:** Sequential Monte Carlo (SMC) filter simulating real-time learning as public health bulletins are released.
8. **Global Sensitivity Analysis:** Sobol variance decomposition identifying the key drivers of epidemic uncertainty.

## 📊 Key Results
- **Subcritical with Variance:** While the median $R_0^{ship}$ is $\approx 0.67$, a strong overdispersion ($k \approx 0.49$) creates a risk of "super-spreading" cascades.
- **The 72-Hour Rule:** Isolation within **3.1 days** of symptom onset is identified as the critical threshold ($\delta^*$) to bring the effective reproduction number below 1.
- **Social vs. Biological:** Sobol indices demonstrate that epidemic size is driven more by social contact structures and isolation speed than by clinical parameters (incubation/infectious periods).

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- High-performance computing recommended for Block 1 and 2 (JAX/Joblib)

### Installation
```bash
git clone https://github.com/your-username/mv-hondius-andv.git
cd mv-hondius-andv
pip install -r requirements.txt
```

### Required Libraries
```text
numpy jax numpyro arviz matplotlib scipy networkx joblib tqdm pandas geopandas SALib
```

## 📈 Figures Generated
The pipeline produces 6 publication-quality figures in the `results/` folder:
- **Fig 1:** Social Network & Reconstructed Transmission Tree.
- **Fig 2:** Extinction Probability & MCMC Posterior Landscape.
- **Fig 3:** Decision Support Heatmap (Isolation vs. PPE).
- **Fig 4:** International Export Risk Choropleth.
- **Fig 5:** Sobol Sensitivity Tornado Plot.
- **Fig 6:** Sequential Bayesian Nowcasting (Learning Curve).

## ✍️ Authors
**C. Mamlankou, J. Agbodoyetin,  F. Hollo and O. Deguenon**  
*ENSGMM / UNSTIM (Université Nationale des Sciences, Technologies, Ingénierie et Mathématiques)*

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

<!-- ---

### Citation
If you use this model or code in your research, please cite:
> *Adetola J., et al. (2026). A Network Hawkes-Branching Model for Andes Virus Transmission Aboard the MV Hondius. Technical Report, ENSGMM.*

--- -->
