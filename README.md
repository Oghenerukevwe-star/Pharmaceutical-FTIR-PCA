# Pharmaceutical FTIR Spectral Analysis Using Principal Component Analysis (PCA)
## Exploring Chemical Spectral Patterns Through Unsupervised Machine Learning

⸻

## 1. Project Overview

Fourier Transform Infrared (FTIR) spectroscopy is an analytical technique used to investigate the vibrational characteristics of molecules and obtain information about their chemical structures.

However, FTIR datasets can contain thousands of spectral measurements, making it challenging to identify patterns and compare multiple samples using visual inspection alone.

This project applies Principal Component Analysis (PCA), an unsupervised dimensionality-reduction technique, to explore similarities and differences in the FTIR spectra of three pharmaceutical compounds:

* Aspirin
* Ibuprofen
* Acetaminophen (Paracetamol)

The objective is to investigate whether multivariate analysis can reveal meaningful spectral patterns and distinguish between pharmaceutical samples based on their spectral responses.

Rather than treating PCA as a black-box classification method, this project also examines the contribution of individual wavenumbers to the principal components and considers the chemical significance of the observed patterns.

## 2. Research Objectives

The project was designed around the following objectives:

1. Explore and understand the structure of a pharmaceutical FTIR dataset.
2. Prepare spectral measurements for multivariate analysis.
3. Apply PCA to reduce the dimensionality of the spectral dataset.
4. Visualise the distribution and similarities of the pharmaceutical samples using PCA score plots.
5. Examine principal component loadings to identify wavenumber regions contributing to spectral variation.
6. Investigate the potential relationship between observed spectral patterns and the chemical characteristics of the compounds.

## 3. Dataset Description

The dataset contains FTIR spectral measurements for three pharmaceutical compounds.

Dataset source: Zenodo – Pharmaceutical FTIR Dataset

**DOI**: [10.5281/zenodo.20517832](https://doi.org/10.5281/zenodo.20517832)

Dataset characteristics

Parameter	Description
Number of samples	150 spectra
Pharmaceutical compounds	3
Aspirin samples	50
Ibuprofen samples	50
Acetaminophen samples	50
Spectral variables	7,468
Wavenumber range	Approximately 400–4,000 cm⁻¹
Data format	CSV

Each pharmaceutical compound is represented by 50 spectral measurements, giving a total of 150 observations.

The original dataset contains wavenumbers as rows and individual pharmaceutical spectra as columns. The data were reorganised so that each spectrum became an observation and each wavenumber became a feature for PCA.

## 4. Computational Methodology

The analysis was performed using Python, with emphasis on data preparation, dimensionality reduction, and visual interpretation.

### 4.1 Data Loading and Inspection

The dataset was imported using Pandas.

Initial inspection was conducted to understand:

* Dataset dimensions and structure.
* Data types.
* Missing values.
* Descriptive statistics.
* Spectral sample distribution.

### 4.2 Data Preparation

The wavenumber column was separated from the spectral measurements.

The spectral data were then transposed to obtain a matrix in which:

* Rows represent individual pharmaceutical spectra.
* Columns represent spectral measurements at different wavenumbers.

The compound names were extracted from the column labels. Replicate suffixes were removed to associate each spectrum with its corresponding pharmaceutical compound.

The resulting data matrix contained 150 observations and 7,468 spectral features.

**Data Preprocessing**

The FTIR dataset was inspected and prepared before applying Principal Component Analysis (PCA).

* The wavenumber column was separated from the spectral intensity measurements.
* The spectral data were transposed so that each spectrum represented an individual observation and each wavenumber represented a feature.
* Compound labels were extracted from the dataset and replicate identifiers were removed to retain the three main pharmaceutical classes: Aspirin, Ibuprofen, and Acetaminophen.
* Missing-value checks were performed to assess data completeness.
* The spectral features were centred automatically by Scikit-learn’s PCA implementation. However, additional feature-wise standardisation to unit variance was not applied in this initial analysis.

This preprocessing approach allowed the principal components to capture patterns of variation across the FTIR spectral measurements while retaining the original relative scale of the spectral variables.


### 4.3 Principal Component Analysis

Principal Component Analysis (PCA) was performed using the PCA module from the Scikit-learn library.

PCA is an unsupervised dimensionality reduction technique that transforms the original spectral variables into a smaller set of orthogonal (uncorrelated) principal components. These components are arranged according to the amount of variance they explain in the dataset.

The PCA model was applied to the prepared FTIR spectral data, and the first two principal components (PC1 and PC2) were retained for visual exploration.

The analysis focused on:

* Explained variance: determining the proportion of total spectral variance captured by each principal component.
* PCA score distributions: examining how the pharmaceutical samples were distributed in the reduced-dimensional space.
* Principal component loadings: identifying the contributions of individual wavenumbers to the principal components.
* Spectral regions: investigating wavenumber regions associated with the observed patterns of variation.

The first two principal components explained approximately 83.2% of the total variance, providing a two-dimensional representation of the dataset while retaining a substantial proportion of its spectral information.


## 5. Results and Preliminary Findings

### 5.1 Explained Variance

The first two principal components captured a substantial proportion of the variation in the original FTIR spectral dataset.

| Principal Component |	Explained Variance |
|---|---|
| PC1 |	72.76% |
| PC2 |	10.45% |
| Combined | Approximately 83.2% |

PC1 accounted for the largest proportion of the total variance, while PC2 captured an additional orthogonal direction of variation.

Together, the first two components explained approximately 83.2% of the total variance, providing a two-dimensional representation of the original high-dimensional dataset while retaining a substantial amount of its spectral information.

### 5.2 PCA Score Plot

The PCA score plot was used to investigate the distribution of the three pharmaceutical compounds in the reduced-dimensional space.

The preliminary visualisation revealed:

* Aspirin samples showed a tendency towards positive PC2 values.
* Ibuprofen samples were more concentrated towards negative PC2 values.
* Acetaminophen samples occupied a comparatively central region.
* Some overlap was observed between the sample distributions.

These observations suggest differences in the spectral variation patterns of the three pharmaceutical compounds. However, the overlap indicates that the first two principal components do not provide complete separation of all samples.

Since PCA is an unsupervised exploratory technique, these distributions should not be interpreted as proof of successful pharmaceutical identification or classification.

### 5.3 Principal Component Loadings

The principal component loadings were examined to investigate the contributions of individual wavenumbers to the variation represented by PC2.

The preliminary loading analysis identified notable contributions around:

* 400–404 cm⁻¹
* 1,707–1,712 cm⁻¹

The region around 1,710 cm⁻¹ falls within the carbonyl stretching region commonly investigated in infrared spectroscopy, making it a potentially relevant region for further examination.

The contribution around 400 cm⁻¹ also warrants investigation, although it occurs close to the lower boundary of the available spectral range.

These observations represent preliminary interpretations of the loading profile rather than definitive functional-group assignments. Further chemical interpretation would require examination of the original FTIR spectra, comparison with relevant reference information, and additional validation.

## 6. Tools and Technologies

| Tool | Application |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical operations |
| Matplotlib | Scientific visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Principal Component Analysis |
| Jupyter Notebook | Interactive computational analysis |
| Git and GitHub | Version control and documentation 

## 7. Repository Structure
```
Pharmaceutical_FTIR_PCA/
│
├── data/
│   └── analgesics.csv
│
├── notebooks/
│   └── pharmaceutical_ftir_pca.ipynb
│
├── results/
│   ├── PCA_Score_Plot.png
│   ├── PC2_Loading_Plot.png
│   └── Average_FTIR_Spectra.png
│
├── README.md
│
└── requirements.txt

```
### PCA Score Plot

![PCA Score Plot](results/PCA_Score_Plot.png)

### PC2 Loading Plot

![PC2 Loading Plot](results/PC2_Loading_Plot.png)

### Average FTIR Spectra

![Average FTIR Spectra](results/Average_FTIR_Spectra.png)

## 8. Scientific Considerations and Limitations

This project is an exploratory computational analysis, and its findings should be interpreted within the limitations of the methodology.

* PCA identifies directions of maximum variance; it does not independently identify pharmaceutical compounds.
* The first two principal components do not capture all the information contained in the original spectral dataset.
* Some overlap between pharmaceutical samples remains in the PCA score plot.
* The initial analysis did not include an additional standardisation step.
* The chemical interpretation of loading peaks requires further investigation and validation.
* No supervised classification, external validation, or pharmaceutical quality-control validation has been performed.

These limitations are important because the purpose of the project is to investigate spectral variation, not to claim a validated method for identifying or authenticating pharmaceutical products.

## 9. Future Work

Further development of this project will focus on improving the analytical depth and evaluating the robustness of the observed patterns.

Planned extensions include:

1. Comparing PCA results before and after appropriate spectral preprocessing.
2. Investigating the effects of mean-centering and scaling.
3. Examining additional principal components.
4. Performing more detailed interpretation of important spectral regions.
5. Exploring hierarchical clustering and other unsupervised learning techniques.
6. Evaluating supervised classification methods where appropriate.
7. Assessing model performance using suitable validation procedures.

An important direction is to investigate how computational methods can complement conventional analytical techniques in pharmaceutical analysis.

## 10. Reproducibility

To reproduce the analysis:

Step 1: Clone the repository

git clone https://github.com/Oghenerukevwe-star/Pharmaceutical-FTIR-PCA.git

Step 2: Navigate into the project directory

cd Pharmaceutical-FTIR-PCA

Step 3: Install the required libraries

pip install -r requirements.txt

Step 4: Open Jupyter Notebook

jupyter notebook

Navigate to the notebooks directory and open pharmaceutical_ftir_pca.ipynb.

Ensure that the dataset is available in the data directory before running the notebook.

## 11. Project Significance

This work aims to develop a stronger understanding of how computational chemistry and data analysis can support the interpretation of analytical measurements.

Pharmaceutical analysis increasingly benefits from integrating experimental techniques with computational approaches. FTIR spectroscopy provides valuable molecular information, while PCA offers a way to explore complex spectral datasets and identify patterns that may not be immediately apparent through conventional visual inspection.

This project represents an initial step towards combining analytical chemistry, chemometrics, and Python-based scientific computing.

⸻

Author

Oghenerukevwe Success Asore

B.Sc. Science Laboratory Technology (Chemistry)

Research Interests:

* Computational Chemistry
* Chemometrics and Multivariate Data Analysis
* Analytical and Pharmaceutical Chemistry
* Spectroscopic Data Analysis
* Machine Learning Applications in Chemistry

⸻

This project was developed as part of an ongoing effort to build practical skills in computational chemistry, scientific programming, and the analysis of chemical datasets.
