# SDNet: Defect-Scale Adaptive Detection for Edge Metal Gear Inspection

[![Journal](https://img.shields.io/badge/Journal-Measurement%20Science%20%26%20Technology-blue)]()
[![mAP](https://img.shields.io/badge/mAP-98.5%25-brightgreen)]()
[![FPS](https://img.shields.io/badge/FPS-180.5-success)]()
[![Jetson TX2](https://img.shields.io/badge/Edge-Jetson%20TX2-orange)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

**SDNet** is an optimization-guided defect-scale adaptive perception framework for **edge metal gear inspection**. It jointly models local evidence preservation, semantic-detail routing, and edge-side cost -- achieving **98.5% mAP** with **180.5 FPS** and efficient deployment on **NVIDIA Jetson TX2**.

<div align="center">
  <img src="figures/Overall architecture of SDNet.jpg" alt="SDNet Overall Architecture" width="85%">
  <p><em>Figure 1: Overall architecture of SDNet. The framework integrates DSCC backbone blocks, S-FPN neck, and detection head for end-to-end defect-scale adaptive perception.</em></p>
</div>

## The Challenge

Metal gears are critical transmission components in industrial machinery. During high-precision machining, their surfaces develop subtle defects -- **micro-scratches** (< 0.1 mm<sup>2</sup>), **tooth fractures**, and **nicks** -- that, while visually minute, can propagate under cyclic loading and cause catastrophic equipment failure.

Detecting these defects is extremely difficult because:

- **Tiny scale**: Defects occupy a minuscule fraction of the gear surface
- **Strong reflections**: Metal surfaces introduce complex texture interference
- **Scale variation**: Different defects (scratches vs. fractures) require different semantic-detail trade-offs
- **Edge deployment**: Real-time inspection demands low latency and power on resource-constrained hardware

Traditional detectors use fixed fusion and compression rules, which cannot adapt to varying defect scales -- a critical limitation for industrial quality control.

<div align="center">
  <img src="figures/gear surfaces.jpg" alt="Metal Gear Surface Defects" width="75%">
  <p><em>Figure 2: Common defects on metal gear surfaces -- scratches, fractures, and nicks -- often obscured by strong reflections.</em></p>
</div>

## Core Innovations

### 1. DSCC -- Dense Spatial-Channel Compression

Mainstream detectors use **1x1 pointwise convolution** for channel reduction, which operates independently at each pixel and **destroys local spatial continuity** -- exactly the information needed to detect micro-scratches.

**DSCC** replaces this with **spatially constrained channel projection**: a 3x3 neighborhood-aware convolution that preserves local edge continuity, gradient direction, and gray-level transitions before channel reduction. A multi-branch design controls computational overhead.

<div align="center">
  <img src="figures/Bottleneck of SDNet.jpg" alt="DSCC Bottleneck" width="60%">
  <p><em>Figure 3: DSCC bottleneck -- multi-branch neighborhood-aware compression that preserves weak defect evidence.</em></p>
</div>

From an information-theoretic perspective, DSCC guarantees that the local neighborhood provides **non-negative additional information** for defect discrimination compared to pixel-independent projection:

<p align="center">
  <code>I(Y; D | X<sub>i,j</sub>, N<sub>i,j</sub>) >= I(Y; D | X<sub>i,j</sub>)</code>
</p>

<div align="center">
  <img src="figures/Spatially constrained channel projection process.jpg" alt="Spatially Constrained Channel Projection" width="65%">
  <p><em>Figure 4: DSCC forward and backward propagation -- neighborhood evidence aggregation before channel reduction, with gradient feedback through the same local domain.</em></p>
</div>

### 2. S-FPN -- Self-Optimizing Feature Pyramid Network

Standard FPN/PAN necks apply **fixed fusion weights** across all scales -- suboptimal when micro-scratches need fine spatial detail while large fractures benefit from high-level semantics.

**S-FPN** introduces **Adaptive Balanced Fusion (ABF)**, where routing coefficients are learned as **scale-dependent semantic-detail preference regulators**. Each layer learns how much detail vs. semantics to pass based on the current defect scale.

<div align="center">
  <img src="figures/S-FPN Network Architecture.jpg" alt="S-FPN Architecture" width="75%">
  <p><em>Figure 5: S-FPN architecture with ABF modules enabling scale-conditioned semantic-detail routing.</em></p>
</div>

### 3. LCSP / DS-LCSP -- Edge-Optimized Blocks

To ensure the S-FPN routing mechanism remains executable on edge hardware, we propose **Lightweight Cross Stage Partial (LCSP)** and **Depthwise Separable LCSP (DS-LCSP)** blocks. These efficiently implement dynamic feature projection while respecting the computational budget of devices like Jetson TX2.

## System Architecture for Edge-IIoT Deployment

SDNet is designed for a **cloud-edge-terminal** industrial IoT architecture:

<div align="center">
  <img src="figures/abatract.png" alt="Cloud-Edge-Terminal Architecture" width="80%">
  <p><em>Figure 6: Cloud-edge-terminal deployment -- edge devices run local SDNet inference and upload only hard cases via MQTT; cloud handles training, version management, and OTA updates.</em></p>
</div>

<div align="center">
  <img src="figures/Metal Gear Surface Collection Platform.jpg" alt="Inspection Platform" width="75%">
  <p><em>Figure 7: Real inspection platform -- industrial camera, ring light source, controller, and inspection target.</em></p>
</div>

## Results

### Main Comparison

SDNet evaluated against 16 mainstream detectors:

| Model | mAP (%) | FPS | Params (M) | GFLOPs | AP: Broken Tooth | AP: Scratch |
|-------|:-------:|:---:|:----------:|:------:|:----------------:|:-----------:|
| SSD | 85.4 | 46.0 | 26.3 | 62.7 | 89.8 | 79.6 |
| CenterNet | 88.4 | 68.0 | 32.7 | 70.5 | 92.5 | 83.9 |
| YOLOv3 | 89.4 | 61.7 | 61.5 | 154.6 | 93.8 | 84.7 |
| YOLOv4 | 91.5 | 36.0 | 64.4 | 142.8 | 95.1 | 86.2 |
| YOLOv5l | 93.7 | 66.7 | 47.0 | 110.0 | 96.9 | 89.4 |
| YOLOX-L | 92.6 | / | 54.2 | 128.4 | 95.2 | 87.8 |
| YOLOv8l | 97.3 | 174.1 | 42.6 | 94.3 | 98.1 | 94.2 |
| YOLOv10-B | 97.5 | 180.2 | 19.1 | 92.0 | 98.2 | 96.5 |
| Faster-RCNN | 86.7 | 7.0 | 136.7 | 214.3 | 91.3 | 82.1 |
| Deformable DETR | 94.6 | 28.5 | 40.1 | 173.2 | 96.5 | 91.8 |
| RT-DETR-R18 | 96.8 | 72.4 | 20.0 | 60.3 | 98.0 | 94.1 |
| ShuffleNetV2 | 89.1 | 195.0 | 18.5 | 55.6 | 92.4 | 83.5 |
| MobileViT-S | 91.8 | 174.1 | 22.1 | 61.3 | 94.6 | 86.7 |
| EfficientFormer-L1 | 93.2 | 166.8 | 12.3 | 38.5 | 95.1 | 88.6 |
| EfficientNet-Lite | 92.3 | 158.2 | 29.4 | 68.9 | 95.8 | 87.1 |
| MobileNetV3 | 87.6 | 182.5 | 16.7 | 49.8 | 90.3 | 81.9 |
| **SDNet (Ours)** | **98.5** | **180.5** | **48.6** | **96.8** | **99.3** | **97.3** |

### Ablation Study

| Baseline | DSCC | S-FPN | mAP (%) | Precision (%) | Params (M) | GFLOPs |
|:--------:|:----:|:-----:|:-------:|:-------------:|:----------:|:------:|
| Yes | -- | -- | 89.4 | 87.6 | 47.0 | 110.0 |
| Yes | Yes | -- | 95.56 | 92.3 | 53.2 | 124.5 |
| Yes | -- | Yes | 97.1 | 96.5 | **45.2** | **91.7** |
| Yes | Yes | Yes | **98.5** | **98.2** | 48.6 | 96.8 |

<div align="center">
  <img src="figures/Ablation experiment diagram of different module combinations.jpeg" alt="Ablation Study" width="70%">
  <p><em>Figure 8: Accuracy-complexity comparison -- SDNet achieves top-right (high mAP, moderate parameters).</em></p>
</div>

### Edge Deployment on NVIDIA Jetson TX2

**System-level performance:**

| Model | mAP (%) | CPU Util. (%) | Power (W) | Peak Temp. (C) |
|-------|:-------:|:-------------:|:---------:|:---------------:|
| **SDNet** | **98.2** | **45** | **7.8** | **57.4** |
| MobileViT-S | 91.8 | 68 | 9.2 | 64.8 |
| EfficientNet-Lite | 92.3 | 56 | 8.1 | 60.6 |

**Latency breakdown (ms/image):**

| Model | Pre. | Backbone | Neck | Head/NMS | **Total** |
|-------|:----:|:--------:|:----:|:--------:|:---------:|
| **SDNet** | 2.1 | 9.6 | 4.8 | **4.1** | **20.6** |
| MobileViT-S | 2.3 | **8.9** | 7.6 | 4.8 | 23.6 |
| EfficientNet-Lite | 2.2 | 10.8 | 6.3 | 4.5 | 23.8 |

**Edge-cloud communication (1,000 frames):**

| Upload Strategy | Data (MB) | Upload Ratio | Latency (ms) | Saving |
|:--------------:|:---------:|:------------:|:------------:|:------:|
| Full-image upload | 1180.4 | 100.0% | 426.3 | 0.0% |
| Periodic upload | 118.2 | 10.0% | 91.7 | 90.0% |
| **Hard-case upload** | **74.6** | **6.3%** | **63.8** | **93.7%** |

### Cross-Dataset Generalization

Tested on three public industrial datasets without domain-specific tuning:

| Model | PCB | Insulator | NEU Steel |
|-------|:---:|:---------:|:---------:|
| Faster-RCNN | 74.72 | 79.40 | 71.30 |
| SSD | 74.91 | 94.50 | 72.10 |
| YOLOv5s | 81.12 | 95.20 | 76.30 |
| YOLOv8n | 91.90 | 96.56 | 76.80 |
| DETR | 90.20 | 97.00 | 77.80 |
| YOLOv11 | 89.50 | 96.00 | 76.60 |
| **SDNet (Ours)** | **92.56** | **97.22** | **78.23** |

<div align="center">
  <img src="figures/Defect Detection Diagram.jpg" alt="Detection Results" width="80%">
  <p><em>Figure 9: Qualitative detection comparison on metal gear samples -- SDNet shows superior localization and fewer missed detections.</em></p>
</div>

<div align="center">
  <img src="figures/Detection images across different datasets.jpg" alt="Cross-Dataset Detection" width="80%">
  <p><em>Figure 10: Cross-dataset detection results on PCB defects, high-voltage insulator defects, and NEU steel surface defects.</em></p>
</div>

<div align="center">
  <img src="figures/loss.png" alt="Training Loss" width="60%">
  <p><em>Figure 11: Training loss convergence curve.</em></p>
</div>

## Main Contributions

1. A **defect-scale adaptive design formulation** that jointly considers local evidence preservation, semantic-detail routing, and edge-computing cost within one practical inspection framework.

2. **Dense Spatial-Channel Compression (DSCC)** -- a spatially constrained channel projection mechanism that preserves local continuity and weak micro-defect evidence suppressed by conventional pointwise projection.

3. **Self-Optimizing Feature Pyramid Network (S-FPN)** with **Adaptive Balanced Fusion (ABF)** -- learns layer- and scale-specific routing preferences so micro-scratches retain fine spatial responses while larger fractures exploit high-level semantics.

4. **LCSP / DS-LCSP** -- lightweight cross-stage partial blocks for efficient edge implementation.

5. Comprehensive **cloud-edge-terminal evaluation** including detection accuracy, latency breakdown, power consumption, thermal behavior, and communication efficiency on **NVIDIA Jetson TX2**, plus **cross-dataset verification** on PCB, insulator, and NEU steel datasets.

## Citation

If you find this work useful, please cite:

```bibtex
@article{Yang2024SDNet,
  title   = {SDNet: Defect-Scale Adaptive Detection for Edge Metal Gear Inspection},
  author  = {Yang, Shuai and Zhou, Jinzhu and Zhou, Lin},
  journal = {Measurement Science and Technology},
  year    = {2024},
  publisher = {IOP Publishing}
}
```

## Code

Code will be released upon publication. Stay tuned!

## License

This project is licensed under the MIT License.

## Acknowledgments

This work was supported by:
- **National Key Research and Development Program of China** (Grant 2022YFB3306101)
- **Natural Science Basic Research Program of Shaanxi** (Grant 2023-JC-JQ-43)
- **National Natural Science Foundation of China** (Grants 52175247 and 52475279)

---

*For any questions or collaboration, please contact: xidian-jzzhou@126.com*
