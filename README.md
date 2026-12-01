# Cashew Plantation Mapping Using Sentinel-2

Comparative evaluation of Random Forest and RBF-SVM
for cashew plantation classification in Benin.

## Dataset
TechnoServe / Radiant Earth, Smallholder Cashew
Plantations in Benin.

Source: https://source.coop/technoserve/cashews-benin

## Experimental design
- Binary cashew versus non-cashew classification
- Sentinel-2 imagery from six acquisition dates
- Single-date and multi-temporal comparisons
- Spatial-block and geographic-region validation
- Held-out test evaluation

## Best held-out test results
- Model: RBF-SVM
- Spectral features: 60
- Accuracy: 0.9309
- Precision: 0.9099
- Recall: 0.9134
- F1-score: 0.9116

## Limitations
Evaluation covers one Benin study area. Geographic
blocks may retain residual spatial dependence.
Cross-country transferability was not evaluated.

## Repository
- notebooks/: Experiment notebooks
- results/: Research metrics and figures
- docs/: Methodology and report
