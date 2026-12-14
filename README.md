# Wafer Map Defect Classification and Yield Modeling (WM-811K)

Python pipeline on the public WM-811K wafer map dataset: pattern classification, yield-loss analysis, yield-model fitting (defect density) and SPC.

**Dataset:** WM-811K (LSWMD), 811,457 wafer maps, of which 172,950 carry a failure-pattern label. Wafer maps use codes 0 = no die, 1 = passing die, 2 = failing die.
Cite: M.-J. Wu, J.-S. R. Jang, J.-L. Chen, "Wafer Map Failure Pattern Recognition and Similarity Ranking for Large-Scale Data Sets," IEEE Trans. Semiconductor Manufacturing, vol. 28, no. 1, pp. 1-12, 2015. The dataset is not included in this repo; get it from Kaggle (`qingyi/wm811k-wafer-map`).

## Pipeline

1. Load and clean: keep labeled wafers, compute per-wafer die counts and yield.
2. Features (24 per wafer): failure density, radial ring densities, angular sector densities, failure centroid offset, radial spread, connected-cluster statistics, Radon-transform statistics.
3. Classifier: Random Forest (300 trees, balanced class weights). Train/test split is **by lot**, so no lot appears in both sets.
4. Yield-loss Pareto by failure pattern.
5. Yield models (Poisson, Murphy, negative binomial) fitted on wafers with no systematic pattern.
6. SPC: I-MR chart on lot-mean yield, Cpk and Ppk.

## Results

### Classification (9 classes, lot-wise test split, 7,175 wafers)

| Class | F1 |
|---|---|
| Edge-Ring | 0.97 |
| Center | 0.95 |
| Near-full | 0.95 |
| none | 0.91 |
| Random | 0.88 |
| Edge-Loc | 0.84 |
| Donut | 0.74 |
| Loc | 0.70 |
| Scratch | 0.56 |

**Macro-F1 = 0.83**, accuracy 0.88. Scratch is the weakest class (recall 0.45), then Loc and Donut. These patterns overlap spatially with other classes and have few samples.

![Confusion matrix](outputs/02_confusion_matrix.png.png)
### Yield-loss Pareto
Edge-Ring wafers are 5.6% of labeled wafers (9,680 of 172,950) but account for **16.0% of all failed dies**, the largest share among classified patterns. Wafers with no recognizable pattern ("none") hold 66.5% of failed dies and represent background random loss.

![Pareto](outputs/04_yield_loss_pareto.png.png)

### Yield models
Fitted to mean yield versus die area across 63 die-size groups (at least 200 pattern-free wafers each).

| Model | D0 (defects/cm²) | Other | RMSE |
|---|---|---|---|
| Poisson | 0.108 | | 0.0345 |
| Murphy | 0.109 | | 0.0344 |
| Negative binomial | 0.260 | alpha = 0.069 | 0.0307 |

The small alpha indicates strongly clustered defects. The negative binomial fit is only modestly better than Poisson in RMSE.

![Yield fit](outputs/05_yield_model_fit.png.png)

### SPC (highest-volume product, 715 lots)
- Lot-mean yield 0.809; control limits 0.787 to 0.831.
- 164 of 715 lots (22.9%) outside control limits.
- Overall spread is 2.4 times the short-term (moving-range) spread (sigma 0.0178 vs 0.0073), indicating drift across the lot sequence.
- Against an **assumed** lower limit of 0.85: Cpk = -1.86, Ppk = -0.77 (negative because the mean lies below that limit). The limit is a placeholder, not a real specification, so these values illustrate the method and are not a capability claim.

![SPC](outputs/06_spc_imr_chart.png.png)

## Assumptions and limitations
- **Die area is estimated**: 300 mm wafer, 3 mm edge exclusion, die area = usable wafer area / dies per wafer. Absolute D0 values are therefore approximate.
- Die count per wafer is used as a proxy for product. Products differ in process maturity, which the yield fit does not separate.
- WM-811K has no timestamps. Lots are ordered by lot number as a stand-in for time, so SPC findings show variation across lot numbers, not confirmed time drift.
- The classifier was trained and evaluated on a class-balanced sample (4,000 of 147,431 "none" wafers plus all pattern wafers). In real production data "none" dominates, so precision on defect classes would be lower.
- WM-811K contains duplicate wafer maps. A lot-wise split removes lot overlap but does not remove identical maps across lots; de-duplication is a planned improvement.

## Reproduce
1. Open a Kaggle notebook with the WM-811K dataset attached (CPU only).
2. Import `wafer_project.ipynb` and run all cells (several minutes).
3. Plots and `results.json` are written to `outputs/`.

## Tools
Python, pandas, NumPy, SciPy, scikit-learn, scikit-image, Matplotlib.

## Next steps
- Remove duplicate wafer maps before splitting.
- Add a CNN baseline and compare against the Random Forest.
- Replace the yield series in the SPC section with parametric data (SRAM SNM, ring-oscillator frequency) and a spec-derived limit.
