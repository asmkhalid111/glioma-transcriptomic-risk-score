# WHO CNS5-Aligned Transcriptomic Risk Score for Adult Diffuse Gliomas

Final Year Design Project (FYDP), Department of Computer Science and Engineering, Daffodil International University.

This study developed a continuous transcriptomic risk score from adult diffuse glioma RNA-seq data. Phase II used WHO CNS5-aligned molecular grades, developed the model on TCGA, evaluated the locked model on CGGA, and assessed the score's association with overall survival after adjustment for clinical and molecular covariates.

- [Phase II Google Colab notebook](notebooks/phase-ii-glioma-transcriptomic-risk-score.ipynb)
- [Input files, run order, and results provenance](docs/phase-ii-reproduction.md)
- [Current project status](CURRENT_STATE.md)
- [Historical research and planning snapshot](https://github.com/asmkhalid111/glioma-transcriptomic-risk-score/tree/5b5c24a6a55d483be84b636441b6bd585d9c7c31)

## Saved Phase II results

| Cohort | Role | Size | Balanced accuracy | Macro-AUROC |
| --- | --- | ---: | ---: | ---: |
| TCGA | Patient-grouped 5 × 5 nested cross-validation | 707 | 0.753 (0.720–0.786) | 0.920 (0.905–0.936) |
| CGGA | Locked linear SVM external evaluation | 504 | 0.567 (0.543–0.590) | 0.876 (0.856–0.895) |

Parentheses show the 95% confidence intervals in the saved notebook output. The CGGA Grade 4 recall was 97.2%, while Grade 3 recall was 1.8%. The score's adjusted hazard ratios were 3.133 in TCGA and 2.273 in CGGA. The respective increases in C-index were 0.0044 and 0.0079.

These values were transcribed from the original Colab run and checked against the thesis draft where reported. The public notebook has cleared cell outputs. The workflow has yet to be rerun from this repository. The project is an academic research analysis.

## Phase I and Phase II

Phase I explored historical grade classification using TCGA alone. Phase II used patient-grouped nested cross-validation, separate external evaluation on CGGA, and an expected-grade score for survival analysis. The original planning records and scientific audit remain available through the historical snapshot above. The notebook also includes a separately executed historical-grade sensitivity analysis for comparison.
