# Collapsing Decision Boundaries

**Simulation-Based Inference for Deadline-Dependent Decision-Making**

This project investigates the recovery and identifiability of parameters in a Drift Diffusion Model (DDM) with a time-dependent collapsing decision boundary. Using **BayesFlow** and **amortized Simulation-Based Inference (SBI)**, we train neural networks to approximate posterior distributions over the model parameters from simulated reaction times and choices.

The central focus is a **deadline-dependent exponential collapsing boundary**, which introduces a nonlinear form of urgency into the traditional evidence-accumulation framework.

---

## 1. Project Overview

The Drift Diffusion Model describes binary decision-making as a process of noisy evidence accumulation. Decisions occur when accumulated evidence reaches one of two decision boundaries.

Rather than using fixed or linearly collapsing thresholds, this project investigates an exponential boundary:

a(t) = a0 (1 − exp [k(T − t)]) 

The boundary contracts towards zero as the decision deadline approaches, allowing the model to represent increasing urgency over time.

The inference procedure focuses on recovering three parameters:

| Parameter | Description |
|:---:|---|
| ν  | Drift rate: determines the direction and rate of evidence accumulation. |
| k | Collapse rate: controls how quickly the decision boundary contracts. |
| a0 | Boundary scale: determines the overall level of the decision threshold. |

The main research objective is to investigate how reliably these parameters can be recovered from simulated behavioural observations and to assess the uncertainty and identifiability of the resulting posterior distributions.

## 2. Methodology

The modelling framework consists of four main stages:

1. **Data simulation:** Generate reaction times and binary accuracy outcomes using the collapsing-boundary DDM.
2. **Prior specification:** Define distributions over the three model parameters and assess their behavioural implications through prior predictive checks.
3. **Amortized inference:** Train a BayesFlow workflow using a DeepSet summary network and a FlowMatching-based inference network.
4. **Posterior evaluation:** Examine parameter recovery, uncertainty, calibration and posterior predictive behaviour.

The inference network learns an approximation to the conditional posterior:

qϕ(θ | x) ≈ p(θ | x)

where (θ = (ν, k, a0)) and (x) represents the observed reaction times and accuracy outcomes.

This allows posterior inference to be performed without repeatedly evaluating an explicit likelihood.

## 3. Repository Structure

The repository contains the following files and directories:

```text
Collapsing-Decision-Boundaries/
│
├── presentation_assets/
│   └── Presentation images and supporting assets
│
├── tmp/
│   └── pdfs/
│       └── Temporary PDF and presentation assets
│
├── DDM_main.ipynb
├── DDM_updated.ipynb
├── DDM_Final.ipynb
│
├── DDM_Final_presentation.tex
├── DDM_Final_presentation_overleaf.zip
│
├── Collapsing Decision Boundaries(Report).pdf
├── Präsentation_Template_Sommersemester_2020__1_.pdf
│
├── experiment-1-RDM.Rdata
├── links.txt
├── LICENSE
└── README.md
```

### Notebooks

| File | Description |
|---|---|
| `DDM_main.ipynb` | Initial implementation of the Drift Diffusion Model and simulation framework. |
| `DDM_updated.ipynb` | Updated implementation incorporating subsequent model and simulation improvements. |
| `DDM_Final.ipynb` | Final project notebook containing the consolidated modelling and inference workflow. |

The notebooks represent different stages of development. For the final implementation, start with `DDM_Final.ipynb`.

### Report and Presentation

| File | Description |
|---|---|
| `Collapsing Decision Boundaries(Report).pdf` | Final project report documenting the model, methodology, inference procedure and findings. |
| `DDM_Final_presentation.tex` | LaTeX source code for the final presentation. |
| `DDM_Final_presentation_overleaf.zip` | Presentation source package for importing into Overleaf. |
| `Präsentation_Template_Sommersemester_2020__1_.pdf` | Original presentation template. |

### Supporting Files

| File | Description |
|---|---|
| `experiment-1-RDM.Rdata` | R data file associated with the experimental data. |
| `presentation_assets/` | Images and supporting materials used in the presentation. |
| `tmp/pdfs/` | Supporting PDF assets and intermediate materials. |
| `links.txt` | Collection of relevant project links and resources. |
| `LICENSE` | Repository licensing information. |

## 4. Model Architecture

The inference workflow is implemented using BayesFlow and consists of two neural-network components:

- **DeepSet summary network:** Encodes trial-level reaction times and accuracy outcomes into a permutation-invariant representation.
- **FlowMatching inference network:** Uses the learned representation to approximate the conditional posterior distribution over the model parameters.

The implemented architecture uses eight layers for each component, a normal base distribution, standardized inputs and an initial learning rate of \(10^{-3}\).

The model targets the joint posterior over:

\[
p(\nu,k,a_0\mid RT,\text{Accuracy}).
\]

Importantly, the network estimates a distribution over possible parameter values rather than simply returning point estimates.

## 5. Running the Project

The primary implementation is provided as a Jupyter notebook.

To get started:

1. Clone the repository:

   ```bash
   git clone https://github.com/hum0urless/Collapsing-Decision-Boundaries.git
   ```

2. Navigate into the project directory:

   ```bash
   cd Collapsing-Decision-Boundaries
   ```

3. Open the final notebook:

   ```bash
   jupyter notebook DDM_Final.ipynb
   ```

4. Execute the notebook cells in sequence to reproduce the simulation, inference and evaluation workflow.

**Dependencies:** The implementation uses Python and the BayesFlow simulation-based inference framework, alongside standard scientific Python libraries. The repository does not currently provide a pinned dependency file, so package versions should be checked against the notebook imports and configuration.

## 6. Research Focus and Limitations

The project places particular emphasis on:

- Recoverability of drift rate and collapsing-boundary parameters.
- Identifiability and potential confounding between boundary scale and collapse rate.
- Calibration and uncertainty quantification through posterior diagnostics.
- The ability of the model to reproduce empirical reaction-time distributions and accuracy.
- Limitations arising from the simplified DDM formulation.

The current simulator deliberately excludes non-decision time, starting-point variability and across-trial drift variability. Consequently, the findings should be interpreted within the scope of this simplified model rather than as a complete account of human decision-making.

## 7. Acknowledgements and References

The project builds on the established Drift Diffusion Model literature, research on collapsing decision thresholds in speed–accuracy trade-offs, and modern simulation-based inference methods.

Key methodological resources include:

- Ratcliff & McKoon (2008), *The Diffusion Decision Model: Theory and Data for Two-Choice Decision Tasks*.
- Katsimpokis et al. (2020), research on diffusion models and collapsing decision thresholds.
- BayesFlow documentation and literature on amortized simulation-based inference.

See the final project report and `links.txt` for further references and resources.

---

**Project:** Collapsing Decision Boundaries  
**Repository:** [hum0urless/Collapsing-Decision-Boundaries](https://github.com/hum0urless/Collapsing-Decision-Boundaries)
