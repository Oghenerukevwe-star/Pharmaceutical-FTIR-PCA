# Pharmaceutical FTIR Spectral Analysis Using Principal Component Analysis (PCA)

## Exploring spectral patterns in aspirin, ibuprofen and acetaminophen using Python

## 1. Overview

This project applies Principal Component Analysis (PCA) to Fourier Transform Infrared (FTIR) spectral data from three pharmaceutical compounds: aspirin, ibuprofen and acetaminophen.

The analysis explores how spectral preprocessing affects dimensionality reduction, visual separation of pharmaceutical compounds and classification performance.

Python was used for spectral data processing, exploratory analysis, PCA and machine learning.

## 2. Objectives

- Explore FTIR spectral patterns across three pharmaceutical compounds.
- Investigate the effect of different preprocessing techniques on PCA.
- Identify spectral regions contributing to variation in the dataset.
- Evaluate classification performance using logistic regression.
- Examine misclassified spectra to understand potential sources of overlap.

## 3. Dataset

The dataset contains 150 FTIR spectra:

- Aspirin: 50 spectra
- Ibuprofen: 50 spectra
- Acetaminophen: 50 spectra

Each spectrum contains 7,468 wavenumber measurements across approximately 400–4,000 cm⁻¹.

Source: [Zenodo Pharmaceutical FTIR Dataset](https://zenodo.org/records/20517832)

The independence of individual spectra and the possibility of repeated measurements require confirmation from the dataset metadata.

## 4. Methodology

### 4.1 Data Preparation

The spectral dataset was loaded using Pandas. The data were organised into a samples-by-features matrix, with compound names extracted from the dataset labels.

### 4.2 Wavenumber Selection

The analysis retained wavenumbers from 600 cm⁻¹ upward, excluding the 2,250–2,450 cm⁻¹ region.

This reduced the number of spectral variables from 7,468 to 6,638.

### 4.3 Spectral Preprocessing

Four preprocessing approaches were investigated:

1. Raw cropped spectra.
2. Standard Normal Variate (SNV) transformation.
3. Second-derivative transformation using the Savitzky–Golay filter.
4. SNV followed by autoscaling.

### 4.4 Principal Component Analysis

PCA was applied to explore dimensionality reduction and identify patterns of variation in the spectral dataset.

The first two principal components were visualised using score plots to compare compound separation under different preprocessing approaches.

### 4.5 Classification

A machine-learning pipeline consisting of PCA with 10 components, StandardScaler and Logistic Regression was evaluated using stratified five-fold cross-validation.

PCA and StandardScaler were fitted within each training fold through the pipeline to reduce data leakage.

## 5. Results and Discussion

### 5.1 Explained Variance

| Preprocessing | PC1 (%) | PC2 (%) |
|---|---:|---:|
| Raw full-range | 72.76 | 10.45 |
| Raw cropped | 72.92 | 9.35 |
| SNV | 45.65 | 26.59 |
| Second derivative | 48.51 | 35.19 |
| SNV + autoscaling | 30.97 | 22.55 |

The results show that preprocessing changed how spectral variation was distributed across the principal components.

### 5.2 PCA Score Plots

The raw cropped spectra showed considerable overlap between compounds.

SNV and second-derivative preprocessing produced clearer visual separation between the compound groups. SNV followed by autoscaling also improved the distribution of spectral variation, although some overlap remained.

### 5.3 Classification Performance

| Preprocessing | Mean accuracy | Standard deviation |
|---|---:|---:|
| Raw cropped | 98.0% | 1.6 percentage points |
| SNV | 99.3% | 1.3 percentage points |
| Second derivative | 99.3% | 1.3 percentage points |

SNV-based classification produced 99.3% mean cross-validation accuracy.

The confusion matrix showed that one acetaminophen spectrum was classified as aspirin, while the remaining 149 spectra were correctly classified.

### 5.4 Investigation of the Misclassified Spectrum

The misclassified spectrum was labelled `Acetaminophen.8`.

Its correlation with the mean spectra of the three compounds was:

- Acetaminophen: 0.483
- Aspirin: 0.361
- Ibuprofen: 0.355

Although its highest correlation was with acetaminophen, the correlations were relatively modest. This suggests that the spectrum did not closely resemble any of the three class-average spectra.

### 5.5 PCA Loadings and Chemical Interpretation

The PCA loading plots were examined to identify spectral regions contributing to variation between the compounds.

Regions around 1,710 cm⁻¹ and 2,850–2,960 cm⁻¹ were among the regions of interest, corresponding to carbonyl and aliphatic C–H stretching vibrations, respectively.

These assignments are preliminary and require comparison with reference spectra and published spectral assignments.

The signs of PCA loadings are arbitrary, so positive and negative loading values should not be interpreted as fixed chemical directions.

### 5.6 Initial Full-Range Analysis

The initial PCA analysis of the full spectral range showed considerable overlap between the compounds.

The PC2 loading also showed strong variation near the lower wavenumber boundary. This region was not treated as a definitive chemical feature in the subsequent interpretation.

## 6. Limitations

- The analysis uses one dataset and has not been validated using an independent external dataset.
- The independence of the 150 spectra and possible repeated measurements require confirmation.
- Classification performance may be affected if spectra from the same physical sample appear in different cross-validation folds.
- Chemical assignments from PCA loadings remain preliminary.

## 7. Future Work

- Confirm the dataset's sample and replicate structure.
- Investigate group-aware cross-validation if repeated measurements are present.
- Validate the classification model using an independent dataset.
- Compare PCA with other dimensionality-reduction and classification techniques.
- Investigate important spectral regions using reference FTIR data.

## 8. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Jupyter Notebook
- FTIR spectroscopy
- Principal Component Analysis
- Logistic Regression

## 9. Repository Structure

```text
Pharmaceutical_FTIR_PCA/
├── data/
│   └── analgesics.csv
├── notebooks/
│   └── pharmaceutical_ftir_pca.ipynb
├── results/
└── README.md
```
## 10. Reproducibility 

Clone the repository:
git clone https://github.com/Oghenerukevwe-star/Pharmaceutical-FTIR-PCA.git

Install the required libraries:
pip install pandas numpy scipy matplotlib seaborn scikit-learn jupyter

Open the notebook from the project directory:
cd Pharmaceutical-FTIR-PCA> py -m notebook

## 11. Author

**Oghenerukevwe Success Asore**
GitHub: Oghenerukevwe-Star

