# Phase II notebook and reproduction notes

Open [`phase-ii-glioma-transcriptomic-risk-score.ipynb`](../notebooks/phase-ii-glioma-transcriptomic-risk-score.ipynb) in Google Colab. The notebook retains the uploaded source cells, including Drive setup, optional analyses, checkpointing, and figure export. Colab metadata and saved outputs were cleared from the public copy. Figures, clinical records, patient-level predictions, and generated checkpoints are held separately.

## Inputs

The persistent Drive setup cell uses `/content/drive/MyDrive/fydp/data` as `DATA`. Mount your own Drive and place manually obtained inputs in that folder, or adjust the paths before running. Several later export cells also use the `/content/drive/MyDrive/fydp` directory.

| Input | How the notebook obtains it |
| --- | --- |
| TCGA-LGG and TCGA-GBM primary tumor RNA-seq quantifications and metadata | GDC API download and local batch cache |
| `mmc2.xlsx` molecular annotations | Supplementary workbook from Ceccarelli et al. (2016), supplied manually |
| TCGA copy-number calls | cBioPortal API calls in the molecular annotation cell |
| `CGGA.mRNAseq_693.RSEM-genes.20200506.txt.zip` | CGGA download, or place the archive in `DATA` |
| `CGGA.mRNAseq_693_clinical.20200506.txt.zip` | CGGA download, or place the archive in `DATA` |
| `CGGA.mRNAseq_325.RSEM-genes.20200506.txt.zip` | CGGA download, or place the archive in `DATA` |
| `CGGA.mRNAseq_325_clinical.20200506.txt.zip` | CGGA download, or place the archive in `DATA` |

Use the original data providers and their access terms. See [data governance](../DATA_GOVERNANCE.md) before sharing research artifacts.

## Run order

1. Run the install and imports/configuration cells. The early Drive/copy cell is an alternative setup path and assumes `/content/data` exists. For the persistent path, run the Drive setup labeled **cell 2:A** after configuration.
2. Build or load the TCGA cache. Place `mmc2.xlsx` in `DATA` directly or use the interactive upload cell. Obtain the four CGGA archives before loading CGGA. If the automated download produces invalid archives, replace them with valid downloads.
3. Keep `LABEL_MODE = "cns5"` for the primary run. Run molecular labeling, cohort harmonization, and the grouped TCGA benchmark before evaluating the locked model on CGGA. The notebook uses an approximate CNS5 mapping for CGGA given the available molecular annotation fields.
4. Run the primary results freeze, CGGA diagnostics, Cox analyses, sensitivity and bootstrap analyses, SHAP and preranked GSEA, and the results manifest. The saved Cox results below come from **Cell 18**, which recalculates the earlier survival analysis.
5. Run the isolated historical-grade comparison before the final checkpoint and figure export. The publication-figure cell loads the checkpoint and historical results from Drive. Check that these outputs came from the intended run before loading them.

The uploaded run used Google Colab. The install cell does not pin package versions, and this repository update did not execute the notebook against its input datasets.

## Results provenance

| Result | Saved notebook section | Value |
| --- | --- | --- |
| TCGA balanced accuracy and macro-AUROC | Cell 9 | 0.753 and 0.920 |
| CGGA balanced accuracy and macro-AUROC | Cells 11 and 16 | 0.567 and 0.876 |
| Historical-grade CGGA macro-AUROC | Isolated historical-grade comparison | 0.752 |
| TCGA adjusted risk-score HR (95% CI) and coefficient p-value | Cell 18 | 3.133 (1.820–5.393), p = 3.75 × 10⁻⁵ |
| CGGA adjusted risk-score HR (95% CI) and coefficient p-value | Cell 18 | 2.273 (1.549–3.337), p = 2.74 × 10⁻⁵ |
| TCGA and CGGA C-index increases | Cell 18 | +0.004388 and +0.007909 |

The thesis draft's Table 4.6 lists the coefficient p-values above. Its prose reports approximately 2.10 × 10⁻⁵ for the separate likelihood-ratio test comparing Cox models with and without the score in each cohort. Cite the test explicitly when reporting either value.
