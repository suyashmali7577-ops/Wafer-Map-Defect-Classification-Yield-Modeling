## Upgrade: duplicate audit and CNN comparison

Notebook: `wafer_upgrade.ipynb`. It checks the benchmark for duplicate wafer maps and compares the Random Forest against a small CNN on the same lot-wise split.

### Method
1. Every labeled wafer map is hashed (shape plus die values); identical maps are flagged as duplicates and only the first copy is kept.
2. The Random Forest is evaluated with and without duplicates. "Leaked" means a test map that is identical to a training map even though the lots differ.
3. A small CNN (3 convolution blocks with batch normalization, class-weighted loss, random flips and 90-degree rotations, 20 epochs) is trained on 32 x 32 versions of the maps (3 channels: no die, pass, fail) using the same de-duplicated lot-wise split as the Random Forest. The test set was not used for tuning.

### Duplicate audit
| | Count |
|---|---|
| Labeled wafers | 172,950 |
| Unique maps | 169,698 |
| Duplicate copies | 3,252 (1.88%) |
| Maps with conflicting labels | 14 |


![Duplicates by class](01_duplicates_by_class.png)


### Effect on the Random Forest
| | Test wafers | Leaked test maps | Macro-F1 |
|---|---|---|---|
| With duplicates | 7,175 | 35 (0.5%) | 0.832 |
| Without duplicates | 7,635 | 0 | 0.838 |

Leakage is very small. The two rows use different train/test splits (different test sets), so the 0.006 difference in macro-F1 is within split-to-split variation and should not be read as an improvement from removing duplicates.

### Random Forest vs CNN (same de-duplicated split)
| Class | Random Forest F1 | CNN F1 |
|---|---|---|
| Center | 0.955 | 0.939 |
| Donut | 0.796 | 0.880 |
| Edge-Loc | 0.810 | 0.825 |
| Edge-Ring | 0.967 | 0.968 |
| Loc | 0.705 | 0.679 |
| Near-full | 0.973 | 0.962 |
| Random | 0.896 | 0.796 |
| Scratch | 0.525 | 0.487 |
| none | 0.917 | 0.826 |
| **Macro-F1** | **0.838** | **0.818** |

The two models are comparable overall. The CNN is better on Donut and slightly better on Edge-Loc; the Random Forest is better on Random and "none". Scratch is the weakest class for both; a possible reason is that resizing to 32 x 32 blurs thin lines, which was not tested.

![F1 comparison](02_rf_vs_nn_f1.png)


![CNN confusion matrix](03_nn_confusion_matrix.png)

### Limitations of this comparison
- One run, one split and one random seed, with no confidence intervals. Differences of about 0.02 in macro-F1 may not be significant, and rare classes (Near-full, Donut) have very few test samples.
- Only exact duplicates are detected; near-duplicates (for example rotated copies) are not.
- The CNN was not tuned (fixed 20 epochs, 32 x 32 input), and the evaluation sample is class-balanced as in the first project.
- The 14 maps with conflicting labels indicate some label noise in the dataset.

### Next steps
- Repeat with several seeds or lot-wise cross-validation and report mean and spread.
- Try a higher input resolution to see whether Scratch improves.
- Detect rotated and mirrored near-duplicates.
