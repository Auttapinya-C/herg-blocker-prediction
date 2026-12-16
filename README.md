# herg-blocker-prediction
Machine learning workflow for hERG blocker classification using ChEMBL bioactivity data, RDKit molecular descriptors, Morgan fingerprints and scaffold-based model evaluation.

## Project Overview

This project develops a ligand-based machine learning workflow to classify compounds as hERG blockers or non-blockers using ChEMBL bioactivity data (CHEMBL240, KCNH2).

The dataset was processed through activity filtering, molecular structure standardisation, duplicate aggregation and removal of compounds with conflicting activity labels. Compounds were represented using nine RDKit molecular descriptors and 2,048-bit Morgan fingerprints (radius 2).

Random Forest and Support Vector Machine (SVM) classifiers were compared using both random and scaffold-based cross-validation. Random Forest was selected for further optimisation because of its lower computational cost, allowing a broader hyperparameter search.

The final tuned Random Forest model was evaluated on an independent scaffold-based test set.

### Key Methods
- ChEMBL bioactivity data extraction and preprocessing
- IC50-based binary classification (10 µM threshold)
- Molecular structure standardisation using RDKit
- Calculation of nine molecular descriptors
- Morgan fingerprint generation (radius 2, 2,048 bits)
- Bemis–Murcko scaffold analysis
- Random Forest and SVM model comparison
- Scaffold-based cross-validation
- Random Forest hyperparameter optimisation
- Decision-threshold analysis
- Applicability-domain and molecular similarity analysis

### Key Results
- Final modelling dataset: 13,559 molecules
- Number of molecular features: 2,057
- Best model: Tuned Random Forest
- Scaffold test ROC-AUC: 0.852
- Scaffold test MCC: 0.550
- Reducing the classification threshold from 0.50 to 0.40 increased blocker recall from 0.740 to 0.843, with an increase in false positives.

### Limitations
- Performance decreased when predicting compounds with scaffolds not represented in the training data.
- A training–validation performance gap indicated overfitting.
- The 10 µM IC50 threshold is a practical classification criterion, not a clinical safety boundary.
- The model is intended for early-stage compound prioritisation and does not replace experimental hERG testing.
