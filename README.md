# ChEMBL GLP-1 receptor bioactivity: a data-quality audit

An audit of a ChEMBL bioactivity export for the glucagon-like peptide 1 receptor (GLP-1R, target CHEMBL1784). This target is associated with the GLP-1 class of blockbuster weight-loss drugs.

The export has 113,886 rows and most of the effort went into working out what those rows actually measure, and filtering to a comparable set (leaving only 21,412 (19%) of them suitable for analysis). I then used that cleaned set to compare the AlogP and molecular weight of active and inactive labelled compounds. Active compounds tend to be more lipophilic and with slightly higher molecular weight. Standard Value appears to show no visible relationship with either descriptor. I explain below why this dataset is not well suited to examine this relationship.

The analysis is in `notebooks/Full_5_step_GLP1_EDA.ipynb`.

## Data-quality findings

### From 113,886 rows to 21,412

| Step | Reason | Rows before | Rows after | Removed | Applies to |
|---|---|---|---|---|---|
| Raw export | All ChEMBL activities for CHEMBL1784: 314 assays, 100 documents, 25 Standard Types | | 113,886 | | All assays |
| Keep Standard Type = Potency | Other types (EC50, % inhibition, rate constants and so on) are in different units and not comparable | 113,886 | 107,577 | 6,309 | All assays |
| Drop 20 empty columns | No values in the retained rows | 107,577 | 107,577 (48 to 28 columns) | 0 | All assays |
| Keep assay CHEMBL2114788 | The other two assays measure agonism, the opposite pharmacology | 107,577 | 103,901 | 3,676 (3,541 + 135) | Removes both agonist assays |
| Remove Standard Value = 28183.8 nM | A single repeated value, see below | 103,901 | 83,355 | 20,546 | CHEMBL2114788 only |
| Remove Comment = inconclusive | Scope choice: keep resolved results only | 83,355 | 21,412 | 61,943 | CHEMBL2114788 only |

The final set has 6,432 active and 14,980 inactive rows. The last two steps were applied after the assay filter, so their counts describe that one assay.

### The export covers many assays; three remain once it is filtered to potency

The export has 314 assays from 100 documents, with a mixture of units (concentrations, rates and percentages). Filtering to Standard Type = Potency leaves 107,577 rows (94%), all in nM. Those rows come from three assays:

- CHEMBL2114788: qHTS of GLP-1R inverse agonists (inhibition mode), 103,901 rows (96.6%)
- CHEMBL2114931: qHTS of GLP-1R agonists, 3,541 rows
- CHEMBL3215152: qHTS of GLP-1R agonists, hit validation, 135 rows

Inverse agonists and agonists have opposite effects on the receptor, so pooling their potencies would mix two different measurements under one column. I kept the inverse-agonist assay only, as it was by far the largest set.

### A placeholder value

20,546 rows (19.8% of the retained assay) have exactly the same Standard Value, 28183.8 nM. They come from 20,517 different molecules, and all are labelled inconclusive or inactive. A single value repeated that often across unrelated compounds is not what measured potencies look like, so I excluded these rows.

The Standard Values in this assay form a regular series in log units, with each value about 1.12 times the one before (steps of 0.05 log units). 28183.8 nM is not the highest value in the data, as the series continues up to 35,481 nM. What is unusual is the sheer quantity of repeats, and that none of its rows are labelled active. It looks like a default assigned to rows with no fitted response, but I cannot confirm that from the export.

### Inconclusive versus inactive

Of the 83,355 rows left, 61,943 (74.3%) are inconclusive, 14,980 (18.0%) are inactive and 6,432 (7.7%) are active. I excluded inconclusive rows and kept active/inactive as a scope choice, because I wanted resolved conclusive results only.

The Standard Value distribution of the inconclusive rows is very similar to that of the full set. That suggests that, where there is no clear response, the value may reflect the curve fit and the tested concentration range rather than a measured potency. The same could be true of some inactive rows (see limitations).

### Redundant, constant and sparse columns

- `Value` is `Standard Value` expressed in µM, so the two are perfectly correlated.
- `#RO5 Violations` is derived from molecular weight and AlogP (plus hydrogen bond donors and acceptors, which are not in the export), so it is not independent of them.
- 17 of the 28 remaining columns hold a single value in the final set (assay, target, units and so on).
- `Molecule Name` (141 non-null, 0.7%) and `Molecule Max Phase` (74 non-null, 0.35%) are almost empty.
- Part 5 of the notebook has five schema checks (expected columns, single assay, no placeholder value, positive values, allowed Comment categories). I wrote them after finding the problems above, they are designed to flag the issues above (assay mix, placeholder value) when run on a fresh export.

## Do AlogP or molecular weight differ between active and inactive compounds?

On the cleaned set (21,412 rows), scatter plots of Standard Value against each descriptor, coloured by Comment (active or inactive), show:

- Most active compounds have an AlogP between about 3 and 7. Inactive compounds cover a wider range, including values below zero where there are very few actives.
- Active compounds lean slightly towards higher molecular weight, with more overlap than for AlogP.
- Standard Value itself shows no visible relationship with either descriptor. The cloud is broad for both active and inactive compounds.

The only relationship I can see is between Comment and the descriptors. Active or inactive is a label from the curve fitting, so this compares the descriptors between the two labels, not potencies. I can't say anything about potency from these plots, because Standard Value on inactive rows is probably not a measured potency (see limitations). These are readings by eye. I did not fit a model or calculate a correlation.

This does not show that lipophilicity matters for GLP-1R inverse agonism specifically. More lipophilic and larger compounds typically do hit more frequently in screens for reasons unrelated to the target, such as aggregation, toxicity to the cells or interference with the readout.

## Limitations

- **A diverse screening set.** The compounds in a qHTS deposit (such as CHEMBL2114788) are a broad library, not related series. Potency differences between unrelated compounds depend on many physicochemical and structural differences, so bulk properties like AlogP and molecular weight are unlikely to explain them. A medicinal chemist would look at potency within a single chemical series, at matched pairs (compounds differing by one change) or at specific structural features. The export has SMILES strings, so this could be possible with RDKit as a future investigation.
- **Values near 10,000 nM may be curve-fit artefacts.** A large share of rows sit at or just above 10,000 nM, including inactive rows I kept (about 42% of the 83,355 rows before inconclusive rows were removed). Some of these may reflect the fit and the top tested concentration rather than a measured potency. The export gives no relation operators (>, <), so I cannot tell which values are bounds.
- **Mostly weak values.** Standard Values run from roughly 100 nM to about 35,000 nM, which is a wide range (about two and a half orders of magnitude). But three quarters of the rows are above about 4,000 nM (Q1 is 3,981 nM and the median is 10,000 nM), and the top of the range is set by what was tested. A minority of compounds are in the low (potent) end.
- **Repeat compounds.** The raw export has 3,811 compounds with more than one row but this was a minor issue in the final set: the final 21,412 rows contained 21,385 unique compounds (only 27 repeats).
- **One assay, one deposit.** The conclusions apply to this qHTS assay and not to GLP-1R in general.

## Data Source

EBI-ChEMBL database, target CHEMBL1784

- https://www.ebi.ac.uk/chembl/
- https://www.ebi.ac.uk/chembl/explore/activities/STATE_ID:3gjC0SVT3LlwiY5hwBTIGg%3D%3D

## Project Structure

```
chembl-glp1-data-audit/
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── notebooks/
│   ├── Full_5_step_GLP1_EDA.ipynb      <- main deliverable, run this first
│   └── daily/                          <- working notebooks, one per EDA step
│       ├── Day_1_GLP1_EDA_Audit.ipynb
│       ├── Day_2_GLP1_EDA_univariate.ipynb
│       ├── Day_3_GLP1_EDA_bivariate.ipynb
│       ├── Day_4_GLP1_EDA_multivariate.ipynb
│       └── Day_5_GLP1_EDA_integrity.ipynb
├── data/
│   └── raw/                            (gitignored)
└── logs/
    ├── day1_validation_log.md
    ├── day2_univariate_log.md
    ├── day3_bivariate_log.md
    ├── day4_multivariate_log.md
    └── day5_integrity_log.md
```

`notebooks/Full_5_step_GLP1_EDA.ipynb` is the complete analysis. The `daily/` notebooks and `logs/` are the working history, kept to show how the analysis developed, including how the assay mix and the placeholder value were found.

## Setup and Run Instructions

**Requirements:** Python 3, Pandas, NumPy, Matplotlib, Seaborn, Jupyter.

```
pip install -r requirements.txt
```

**Data:** place the raw ChEMBL export (`chembl_glp1.csv`) in `data/raw/`. It is not included in the repository (see `.gitignore`), so re-export it from the ChEMBL link above if needed. The raw export is not pre-filtered, and the notebook does all the filtering.

**Run:** open `notebooks/Full_5_step_GLP1_EDA.ipynb` and run top to bottom.

## How this was built

I used Claude as a tutor and reviewer. It explained ChEMBL's data fields and assay types, suggested data fields to audit, suggested the structure of the final notebook, wrote generic example code for the schema checks (which I adapted), and drafted this README (which I then edited). I ran every analysis and made the filtering and exclusion decisions. I also pushed back on some of its suggestions: Claude incorrectly suggested potencies followed a half-log dilution pattern and that it was a sign of invalid data.
