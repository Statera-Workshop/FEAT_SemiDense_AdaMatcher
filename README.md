# FEAT_SemiDense_AdaMatcher

**PAI-SG Phase 11 `AdaMatcher` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| AdaMatcher | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.990 | 5 / 5 |

## Method

Co-visible area prediction and many-to-one assignment (no scale alignment step). Reference: assuming no motion; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Huang et al., Adaptive assignment for geometry aware local feature matching, CVPR 2023

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: share of all co-visible 8x8 cells matched within 3 px.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_adamatcher` | 0.990 | 0.044 | 0.244 | 1.796 -> 0.516 | pass |
| 778 | `fm_adamatcher_s778` | 0.990 | 0.044 | 0.244 | 1.814 -> 0.514 | pass |
| 779 | `fm_adamatcher_s779` | 0.990 | 0.044 | 0.244 | 1.775 -> 0.514 | pass |
| 780 | `fm_adamatcher_s780` | 0.990 | 0.044 | 0.244 | 1.827 -> 0.517 | pass |
| 781 | `fm_adamatcher_s781` | 0.990 | 0.044 | 0.244 | 1.784 -> 0.514 | pass |

All 5 finished seeds: mean 0.990, range 0.990 - 0.990 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 830226 |
| bs | 8 |
| simple_reference | 0.0438 |
| train_min | 6.3 |
| peak_vram_gb | 1.21 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_adamatcher_model.pth` (3.4 MB), SHA-256 `283ab4d6a996fe133965a811a6512ae50426637625d556570351d1f9dbafa12a`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model adamatcher --name fm_adamatcher
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
