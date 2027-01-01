# EGFR Inhibitor Bioactivity and Structure–Activity Analysis

*A cheminformatics and exploratory structure–activity analysis of EGFR inhibitors using ChEMBL data.*

**Tools:** Python · SQL · ChEMBL · RDKit · Jupyter · scikit-learn

---

## Project overview

This project investigates relationships between the chemical structures, physicochemical properties and reported biological activity of inhibitors of the epidermal growth factor receptor (EGFR).

Experimental bioactivity data were retrieved from ChEMBL target **CHEMBL203** and processed using Python and SQL. The workflow combines bioactivity analysis, mutation and assay context, RDKit-based molecular descriptor calculation, Morgan fingerprint similarity, matched molecular pair (MMP) exploration and a supporting machine-learning analysis.

**Research question:** How are the chemical structures and physicochemical properties of EGFR inhibitors related to their reported biological activity?

Machine learning is used as a supporting exploratory analysis, not as the central scientific result.

## Project results at a glance

| Dataset / analysis | Result |
|---|---:|
| Original ChEMBL records | 26,600 |
| Eligible exact IC50 records in nM | 19,643 |
| Unique molecules in the eligible bioactivity dataset | 10,851 |
| Unique assays | 2,042 |
| Valid structure observations | 19,626 |
| Unique canonical structures | 10,834 |
| Morgan fingerprint sample | Up to 1,000 unique structures |
| Same-assay MMP pair observations | 827 |
| Unique same-assay molecule pairs | 628 |
| Random Forest test R² | 0.3266 |
| Random Forest test MAE | 0.8950 |
| Random Forest test RMSE | 1.1466 |

## Workflow and findings

### 1. Bioactivity data preparation

The original dataset contained 26,600 ChEMBL records. The primary bioactivity analysis retained 19,643 records satisfying all of the following criteria:

- Activity type: IC50
- Standard relation: exact (`=`)
- Standard unit: nM
- Standard value: positive and non-missing

For IC50 values reported in nM, pIC50 was calculated as:

\[
pIC_{50} = 9 - \log_{10}(IC_{50}\;[\mathrm{nM}])
\]

The resulting pIC50 values had a mean of **7.0585**, median of **7.1549**, and standard deviation of **1.3826**. Extreme observations were inspected and not automatically removed solely because they appeared unusual.

#### pIC50 distribution

![Distribution of EGFR inhibitor pIC50](figures/pic50_distribution.png)

### 2. Mutation and assay context

Mutation and assay annotations were examined to understand the experimental context of the reported activity values.

- Records with usable mutation annotations: **3,443 (17.53%)**
- Records without usable mutation annotations: **16,200 (82.47%)**
- Most records with a specified assay type were in category B.

Annotation completeness limits mutation-specific and assay-specific interpretation. Missing mutation information must not be interpreted as wild-type status, and observed differences do not establish that a mutation alone caused an activity difference.

![pIC50 across common mutation annotations](figures/mutation_activity_comparison.png)

### 3. Molecular descriptor analysis

RDKit was used to process molecular SMILES, generate canonical structures and calculate six physicochemical descriptors:

- Molecular Weight
- LogP
- Topological Polar Surface Area (TPSA)
- Hydrogen Bond Donors (HBD)
- Hydrogen Bond Acceptors (HBA)
- Rotatable Bonds

The structure-processing dataset contained **19,626 valid structure observations** and **10,834 unique canonical structures**.

![Physicochemical descriptor distributions](figures/descriptor_distributions.png)

![Descriptor correlation heatmap](figures/descriptor_correlation.png)

The descriptor analysis is exploratory. Correlations describe observed associations and do not establish causal relationships with EGFR inhibitory activity.

### 4. Molecular fingerprints and similarity

Morgan fingerprints were generated using radius 2 and 2,048 bits. Pairwise Tanimoto similarity was calculated for a sample of up to 1,000 unique canonical structures, producing 499,500 pairwise comparisons when the full sample was available.

The similarity analysis provides a view of structural resemblance within the sampled compounds. Similarity does not guarantee similar biological activity, and identical fingerprints do not necessarily prove identical molecular structures.

![Tanimoto similarity distribution](figures/tanimoto_similarity_distribution.png)

### 5. Matched molecular pair exploration

RDKit MMPA fragmentation was used to generate candidate molecular transformations from a sample of 500 unique molecular structures.

The analysis produced:

| MMP analysis stage | Result |
|---|---:|
| Candidate pair records | 442,829 |
| Single-substitution candidate records | 44,392 |
| Unique molecule pairs after filtering | 17,533 |
| Unique shared cores | 1,455 |

These are candidate-generation and filtering results. They should not be interpreted as proof that every candidate is a chemically validated MMP.

#### Same-assay bioactivity comparison

Candidate pairs were connected to experimental bioactivity records and compared only where both molecules had measurements in a common assay.

This yielded **827 same-assay pair observations**, representing **628 unique molecule pairs** across **129 common assays**.

| Activity direction in Molecule 2 | Pair observations | Percentage |
|---|---:|---:|
| Lower pIC50 | 416 | 50.30% |
| Higher pIC50 | 308 | 37.24% |
| No difference | 103 | 12.45% |

![Same-assay MMP activity direction](figures/same_assay_mmp_activity_direction.png)

The comparisons show both increases and decreases in reported pIC50. They generate hypotheses for further SAR investigation but do not establish that a substituent change alone caused the observed difference.

### 6. Supporting exploratory machine learning

A Random Forest regression model was trained using six physicochemical descriptors to explore whether these features contain predictive information about pIC50.

Repeated measurements of the same canonical structure were kept in the same partition using a structure-level 80:20 train/test split:

- Training observations: **15,603**
- Testing observations: **4,023**
- Shared canonical structures between partitions: **0**

#### Model performance

| Metric | Mean baseline | Random Forest |
|---|---:|---:|
| R² | -0.0001 | 0.3266 |
| MAE | 1.1533 | 0.8950 |
| RMSE | 1.3973 | 1.1466 |

The Random Forest performed better than the mean-based baseline on this test partition. The result indicates that the six descriptors contain some predictive information, while substantial unexplained variation remains.

#### Feature importance

The three highest feature-importance values were:

| Descriptor | Feature importance |
|---|---:|
| Molecular Weight | 0.3113 |
| TPSA | 0.2422 |
| LogP | 0.2129 |

![Random Forest feature importance](figures/random_forest_feature_importance.png)

Feature importance describes how the fitted model used the input features; it does not show that these properties cause changes in EGFR activity.

![Actual versus predicted pIC50](figures/actual_vs_predicted_pic50.png)

![Random Forest prediction error distribution](figures/prediction_residual_distribution.png)

There were **335 test observations (8.33%)** with absolute prediction errors greater than 2 pIC50 units. The model is exploratory and has not been externally validated.

## Key conclusions

- The ChEMBL dataset provides a substantial collection of reported EGFR IC50 measurements, although annotation completeness and experimental heterogeneity constrain interpretation.
- RDKit-based descriptor analysis provides a compact view of the physicochemical properties of the available molecular structures.
- Morgan fingerprint similarity identifies structural resemblance among sampled compounds, but similarity alone does not imply similar potency.
- MMP analysis generates candidate structural transformations, and same-assay comparisons reveal both higher and lower pIC50 values following the observed molecular differences.
- A Random Forest model using six physicochemical descriptors outperformed a mean baseline, but its moderate test performance indicates that these descriptors do not capture all factors associated with EGFR inhibitory activity.

## Limitations

- ChEMBL measurements may come from different assays, laboratories and experimental conditions.
- Missing mutation or assay annotations limit subgroup interpretation.
- The absence of a data validity comment does not guarantee that a measurement is error-free.
- Descriptor and fingerprint representations do not capture every chemical or biological factor.
- Similarity and MMP pair observations are not necessarily statistically independent.
- The MMP analysis uses a sampled set of 500 unique molecular structures and generates candidates that require further chemical and experimental assessment.
- Same-assay comparisons improve comparability but do not eliminate all experimental variability.
- The machine-learning model uses six physicochemical descriptors and does not directly represent detailed molecular connectivity, protein structure or binding interactions.
- Model performance depends on the dataset and validation design. Independent external validation is required before making broader predictive claims.
- Computational associations do not establish causation or confirm experimental potency.

## Repository structure

The repository is organised to provide the notebook, documentation and selected outputs while keeping large source and intermediate datasets out of version control.

```text
EGFR_Bioactivity_SAR/
├── .gitignore
├── README.md
├── requirements.txt
├── notebooks/
│   └── EGFR_Bioactivity_SAR_Complete_Notebook.ipynb
├── figures/
│   ├── pic50_distribution.png
│   ├── mutation_activity_comparison.png
│   ├── descriptor_distributions.png
│   ├── descriptor_correlation.png
│   ├── tanimoto_similarity_distribution.png
│   ├── same_assay_mmp_activity_direction.png
│   ├── random_forest_feature_importance.png
│   ├── actual_vs_predicted_pic50.png
│   └── prediction_residual_distribution.png
├── results/
│   ├── EGFR_Exploratory_Model_Metrics.csv
│   ├── EGFR_Mutation_Summary.csv
│   ├── EGFR_ML_Feature_Importance.csv
│   └── EGFR_ML_Model_Performance.csv
└── reports/
    └── [Final project report, if included]
```

The exact repository contents may vary depending on which reports and result files are published. The figures directory should contain the image files referenced above.

## Data availability and file exclusions

The original bioactivity data used in this project were retrieved from the **ChEMBL database**, using EGFR target **CHEMBL203**.

The original ChEMBL CSV, SQLite database and intermediate processed datasets are not included in this GitHub repository because of their file sizes. These files were retained locally rather than uploaded with the source code and documentation. The `.gitignore` file lists selected local data and database paths to prevent them from being tracked by Git.

The exclusion of these files does not mean that the analyses were performed without them. They were used during the project and the reported results were generated from the working datasets.

Researchers wishing to reproduce the analysis can obtain the original EGFR bioactivity data from ChEMBL using target CHEMBL203, then follow the data preparation and analysis steps documented in the notebook. The processed datasets, molecular descriptors, fingerprints, similarity results and other intermediate outputs can be regenerated by running the workflow.

The repository includes the notebook, dependency list, figures and selected summary results so that the methods and principal findings can be inspected without downloading every intermediate file.

**Original data source:** [ChEMBL database](https://www.ebi.ac.uk/chembl/)

**Target:** Epidermal Growth Factor Receptor (EGFR)  
**Target ChEMBL ID:** CHEMBL203

Please follow ChEMBL's data access and citation guidance when retrieving or redistributing source-derived data.

## Reproducibility and setup

To reproduce the analysis:

1. Clone or download this repository.
2. Obtain the EGFR / CHEMBL203 bioactivity CSV from ChEMBL.
3. Place the downloaded CSV in the input directory expected by the notebook (for example, `data/input/`).
4. Check the input filename and update the notebook's file path if necessary.
5. Install the dependencies listed in `requirements.txt`.
6. Update `PROJECT_DIR` in the notebook to point to the local project root.
7. Run the notebook from top to bottom.

### Example environment setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook
```

**Note:** RDKit installation can depend on the operating system and Python environment. If installing it through `pip` fails, use the installation instructions provided by the [RDKit documentation](https://www.rdkit.org/docs/Install.html).

The notebook may create local data, database and output files when it is run. These generated files are not required to be committed to GitHub.

## Author

**Ganesh Chowdary**  
B.Tech Biotechnology

**Research interests:** Bioinformatics, Cheminformatics, Computational Drug Discovery, AI in Drug Discovery and Structure–Activity Relationship Analysis.
