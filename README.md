
# Supporting Information

## Machine Learning–Guided Prediction and DFT Assessment of Static First Hyperpolarizability in Donor–π–Acceptor Chromophores

This repository contains the supporting information and computational resources associated with the research paper entitled *Machine Learning–Guided Prediction and DFT Assessment of Static First Hyperpolarizability in Donor–π–Acceptor Chromophores*.

The study presents an integrated machine-learning (ML) and density functional theory (DFT) computational framework for predicting the static first hyperpolarizability (β<sub>avg</sub>) of donor–π–acceptor (D–π–A) chromophores. The approach combines molecular structural descriptors and DFT-derived electronic descriptors to develop predictive regression models, screen newly generated molecular candidates, and assess selected molecules through quantum-chemical calculations.

## Research Overview

The study involves the following computational investigations:

- Construction of a molecular dataset comprising 409 D–π–A molecular records.
- Geometry optimization and quantum-chemical calculations at the CAM-B3LYP/6-31G(d,p) level of theory.
- Generation of 217 two-dimensional molecular descriptors using RDKit.
- Descriptor reduction from 217 to 169 descriptors through correlation analysis, followed by removal of zero-variance descriptors to obtain 109 structural descriptors.
- Integration of 109 structural descriptors with 13 DFT-derived electronic descriptors, resulting in a final feature set of 122 descriptors.
- Evaluation of 12 regression algorithms using an 80:20 training–test split.
- Selection of six regression models for virtual screening of 75 newly generated D–π–A molecular candidates.
- Selection of eight candidates for DFT validation and detailed electronic-structure analysis.

## Repository Contents

The repository includes the following supporting materials:

| File | Description |
|---|---|
| `Supporting_Data.xlsx` | Contains the computational dataset used in the study, including the 409 D–π–A molecular records, molecular structural descriptors, DFT-derived electronic descriptors, and supporting data used for machine-learning model development and evaluation. |
| `Descriptor_Tables.docx` | Provides the supplementary molecular descriptor tables, documenting the structural and electronic features used to characterize the investigated chromophores. These descriptors include RDKit-derived molecular properties and DFT-calculated electronic parameters used in the 122-feature dataset. |
| `Research_Paper_Figures.pptx` | Contains the research figures and graphical representations associated with the study, including computational workflow illustrations, molecular structures, machine-learning results, model-performance comparisons, and electronic-structure analysis figures. |
| `Final_research_notebook.ipynb` | Provides the Jupyter Notebook containing the computational and machine-learning workflow, including data processing, descriptor preparation, model development, performance evaluation, and virtual-screening analysis. |

## Machine Learning Models

Twelve regression algorithms were evaluated for predicting static first hyperpolarizability (β<sub>avg</sub>):

1. Linear Regression
2. Multilayer Perceptron (MLP)
3. Ridge Regression
4. Lasso Regression
5. Elastic Net
6. Gaussian Process Regression
7. Random Forest
8. Extra Trees
9. Gradient Boosting
10. XGBoost
11. LightGBM
12. CatBoost

Linear Regression achieved the highest reported coefficient of determination (R² = 0.967) and the lowest RMSE (6.27 × 10⁻³⁰ esu). The MLP model achieved the lowest MAE (4.36 × 10⁻³⁰ esu).

The six selected models were subsequently applied to the virtual screening of 75 newly generated molecular candidates.

## Gaussian Computational Outputs

Gaussian computational output files for the eight selected D–π–A molecular candidates are provided as a separate downloadable archive through the GitHub Releases section.

**Download the computational output archive:**

[Download Gaussian Outputs for Eight Selected Molecules](https://github.com/laibanaeem671-sudo/Supporting-Information-ML-NLO/releases/download/v1.0/output.calculations.of.8.selected.molecules.7z)

[View Release Details](https://github.com/laibanaeem671-sudo/Supporting-Information-ML-NLO/releases/tag/v1.0)

## Computational Workflow

The computational workflow comprises the following stages:

1. Molecular library construction and dataset preparation.
2. DFT calculations and molecular descriptor generation.
3. Descriptor engineering and feature selection.
4. Comparative evaluation of twelve regression algorithms.
5. Virtual screening of 75 newly generated molecular candidates using six selected models.
6. Selection of eight candidates for DFT validation.
7. Electronic-structure analysis using frontier molecular orbitals (FMO), molecular electrostatic potential (MEP), electron localization function (ELF), localized orbital locator (LOL), and electron–hole analysis.

## Data Availability

The supporting molecular dataset, descriptor tables, research figures, and machine-learning notebook are publicly available in this GitHub repository.

The Gaussian computational output files for the eight selected molecular candidates are available as a downloadable archive in the [GitHub Releases (v1.0)](https://github.com/laibanaeem671-sudo/Supporting-Information-ML-NLO/releases/tag/v1.0) section.

## Citation

Please cite the associated research paper when using these supporting materials.

**Research paper title:**

Machine Learning–Guided Prediction and DFT Assessment of Static First Hyperpolarizability in Donor–π–Acceptor Chromophores.
