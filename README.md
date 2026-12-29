# POSE_Lift3D_PoseFormer

**PAI-SG Phase 11 `PoseFormer` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PoseFormer | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.568 | 5 / 5 |

## Method

Spatial then temporal transformer. Reference: the mean 3D pose; minimum 0.30.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Zheng et al., 3D human pose estimation with spatial and temporal transformers, ICCV 2021

## Results

Data: SYNTHETIC 3D joint-angle sequences seen by a pinhole camera: 9 noisy 2D frames to the root-relative 3D pose of the centre frame; 8,192 fixed test sequences. No motion-capture data.

Value: skill = 1 - MPJPE / MPJPE of the mean pose.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_poseformer` | 0.568 | 0.000 | 0.300 | 0.171 -> 0.095 | pass |
| 778 | `po_poseformer_s778` | 0.567 | 0.000 | 0.300 | 0.174 -> 0.095 | pass |
| 779 | `po_poseformer_s779` | 0.564 | 0.000 | 0.300 | 0.172 -> 0.096 | pass |
| 780 | `po_poseformer_s780` | 0.569 | 0.000 | 0.300 | 0.175 -> 0.094 | pass |
| 781 | `po_poseformer_s781` | 0.571 | 0.000 | 0.300 | 0.174 -> 0.094 | pass |

All 5 finished seeds: mean 0.568, range 0.564 - 0.571 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 4214129 |
| bs | 256 |
| train_min | 4.4 |
| mpjpe_m | 0.0943 |
| mpjpe_mean_pose_m | 0.218 |
| peak_vram_gb | 0.4 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_poseformer_model.pth` (16.9 MB), SHA-256 `990ba41d54de46644db1f49b78917712aaac07ee19cc01a5661b93d48b8af35e`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model poseformer --name po_poseformer
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
