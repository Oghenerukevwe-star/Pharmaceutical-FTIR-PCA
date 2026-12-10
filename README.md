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
| Python | Primary programming language for computational analysis |
| Pandas | Loading, inspecting, and preparing FTIR spectra data |
| NumPy | Numerical operations and array manipulation |
| Matplotlib | Generating PCA score plots, loading plots, and spectral visualizations |
| Seaborn | Statistical visualisation and graphical presentation |
| Scikit-learn | Implementing Principal Component Analysis and calculating explained variance |
| Jupyter Notebook | Interactive development, analysis and documentation of computational workflows |
| Git and GitHub | Version control, project documentation, and code sharing | 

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

```

## 8. Visual Results

The following figures present the main visual outputs generated during the FTIR spectral analysis and PCA.

### 8.1 PCA Score Plot

![PCA Score Plot](results/PCA_Score_Plot.png)

### 8.2  PC2 Loading Plot

![PC2 Loading Plot](results/PC2_Loading_Plot.png)

### 8.3 Average FTIR Spectra

![Average FTIR Spectra](results/Average_FTIR_Spectra.png)

## 9. Scientific Considerations and Limitations

This project represents an exploratory computational analysis of pharmaceutical FTIR spectra. Therefore, the findings should be interpreted within the scope and limitations of the methodology employed.

The following limitations are acknowledged:

* Unsupervised analysis: PCA identifies directions of maximum variance in the dataset but does not independently identify or authenticate pharmaceutical compounds.
* Dimensionality reduction: The first two principal components explain approximately 83.2% of the total variance, meaning that some spectral information is not represented in the two-dimensional projection.
* Sample overlap: The PCA score plot shows some overlap between pharmaceutical samples, indicating that the first two components do not achieve complete visual separation.
* Feature scaling: Additional feature-wise standardisation to unit variance was not performed. Consequently, the analysis retained the original relative scale of the spectral variables after PCA centring.
* Chemical interpretation: The observed loading contributions require further investigation before specific chemical assignments can be established.
* Validation: No supervised classification, external validation, or pharmaceutical quality-control validation was performed.

These limitations are important because the objective of this project is to investigate patterns of spectral variation using PCA, rather than to claim a validated method for pharmaceutical identification, authentication, or quality control.

## 10. Future Work

Further development of this project will focus on improving the analytical depth, investigating alternative data-processing approaches, and evaluating the robustness of the observed spectral patterns.

Planned extensions include:

1. Spectral preprocessing: Comparing PCA results obtained from the original spectra with results from appropriately preprocessed data.
2. Feature scaling: Investigating the effects of different scaling approaches, including unit-variance scaling, on the PCA results.
3. Additional principal components: Examining higher-order components to identify spectral variation not captured by the first two components.
4. Chemical interpretation: Conducting more detailed investigations of influential wavenumber regions using relevant spectroscopic references.
5. Unsupervised learning: Exploring hierarchical clustering and other chemometric techniques to investigate relationships among the pharmaceutical samples.
6. Supervised classification: Evaluating suitable classification algorithms to determine whether the compounds can be distinguished more reliably.
7. Model validation: Applying appropriate validation procedures and independent test data to assess the reliability and generalisability of any developed classification models.

An important direction for future development is to investigate how computational chemistry, chemometrics, and machine learning can complement conventional analytical techniques in pharmaceutical analysis.

## 11. Reproducibility

The analysis can be reproduced using the project files available in this repository.

Step 1: Clone the repository

git clone [Oghenerukevwe-star](https://github.com/Oghenerukevwe-star/Pharmaceutical-FTIR-PCA.git)

Step 2: Navigate into the project directory

cd Pharmaceutical-FTIR-PCA

Step 3: Install the required libraries

Install the Python libraries used in the analysis:

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Step 4: Launch Jupyter Notebook

jupyter notebook

Navigate to the notebooks directory and open pharmaceutical_ftir_pca.ipynb.

Ensure that the dataset is available in the data directory before running the notebook cells.
When reproducing the analysis, open the notebook from the notebooks directory so the relative paths resolve correctly.

## 12. Project Significance

This project demonstrates how computational methods can complement experimental analytical techniques in the investigation of pharmaceutical materials.

FTIR spectroscopy provides information about molecular vibrations and chemical bonding, while Principal Component Analysis (PCA) offers a computational approach for exploring complex spectral datasets, reducing dimensionality, and identifying patterns of variation that may not be readily apparent through conventional visual inspection.

By integrating FTIR spectral analysis with Python-based scientific computing, this project provides practical experience in applying chemometric methods to chemical data.

It also establishes a foundation for further work involving computational chemistry, machine learning, and data-driven approaches to pharmaceutical analysis. These approaches could contribute to the development of more efficient analytical workflows and support further investigations into pharmaceutical identification and quality assessment.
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

This project was developed as part of an ongoing effort to build practical skills in computational chemistry, scientific programming, and data-driven analysis of chemical datasets.

**GitHub:** [https://github.com/Oghenerukevwe-star](https://github.com/Oghenerukevwe-star)
