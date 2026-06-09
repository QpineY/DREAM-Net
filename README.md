# DREAM-Net: A Depth-Reliable and Efficient Attention-guided Multimodal Network for RGB-D Underwater Instance Segmentation

<div align="center">

[![Dataset](https://img.shields.io/badge/Dataset-TurbidDepth--Inst-blue.svg)](#dataset)  [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)  [![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)  [![PyTorch](https://img.shields.io/badge/PyTorch-2.2.2-orange.svg)](https://pytorch.org/)

</div>

<p align="center">
  <img src="fig\1.png" alt="DREAM-Net Architecture" width="800">
</p>

## 📋 Abstract

**DREAM-Net** is a depth-reliable and efficient attention-guided multimodal network designed for RGB-D underwater instance segmentation. This work addresses the fundamental challenges of underwater imagery including color degradation, turbidity, weak object boundaries, and large scale variations.

### Key Features

- 🌊 **Bilateral Scale-aware Mid-level Fusion Pyramid (BSMFP)**: Performs P3/P4 fusion to preserve spatial details while retaining semantic abstraction
- 🎯 **Reliability-Guided Cross-modal Compensation (RGCC)**: Injects depth information stably through gated residual compensation instead of direct feature stacking
- 🔍 **Receptive-field Coordinate Attention Aggregation (RCAA)**: Enhances boundary-sensitive feature representation
- 📊 **TurbidDepth-Inst Dataset**: A turbidity-aware RGB-D benchmark with 5,666 paired RGB-depth images and 30,171 annotated instances


## 📑 Table of Contents

- [Highlights](#-highlights)
- [Installation](#-installation)
- [Dataset](#-dataset)
- [Training](#-training)
- [Evaluation](#-evaluation)
- [Model Architecture](#-model-architecture)
- [Results](#-results)
- [Citation](#-citation)
- [Acknowledgments](#-acknowledgments)
- [License](#-license)

---

## 🎯 Highlights

### Why DREAM-Net?

Underwater instance segmentation faces unique challenges that general-purpose models cannot adequately address:

| Challenge | Traditional Approach | DREAM-Net Solution |
|-----------|---------------------|-------------------|
| **Color Degradation** | RGB-only features | RGB-D multimodal fusion with depth compensation |
| **Weak Boundaries** | Fixed receptive fields | Receptive-field coordinate attention (RCAA) |
| **Unreliable Depth** | Direct concatenation | Reliability-guided gated compensation (RGCC) |
| **Scale Variation** | Deep-level fusion (P4/P5) | Mid-level fusion (P3/P4) for better detail preservation |

### Method Overview



DREAM-Net adopts a **Backbone-Encoder-Decoder** architecture:

1. **Dual-branch Backbone**: Independent RGB and depth feature extraction
2. **BSMFP Encoder**: Bilateral scale-aware mid-level fusion at P3/P4
3. **RGCC Module**: Reliability-guided cross-modal compensation with gated residual mechanism
4. **RCAA Module**: Receptive-field coordinate attention for boundary enhancement
5. **FPN-PAN Neck + Segmentation Head**: Multi-scale feature aggregation and instance mask prediction

<p align="center">
  <img src="fig\fig2.png" alt="Method Overview" width="900">
</p>
<p align="center">
  <img src="fig\fig3.png" alt="Method Overview" width="900">
</p>
<p align="center">
  <img src="fig\fig4.png" alt="Method Overview" width="900">
</p>
---

## 🚀 Installation

### Prerequisites

- Python 3.10+
- CUDA 12.1+
- PyTorch 2.2.2+

### Environment Setup

```bash
# Clone the repository
git clone https://github.com/your_username/DREAM-Net.git
cd DREAM-Net

# Create conda environment
conda create -n dreamnet python=3.10
conda activate dreamnet

# Install PyTorch (CUDA 12.1)
pip install torch==2.2.2 torchvision==0.17.2 --index-url https://download.pytorch.org/whl/cu121

# Install other dependencies
pip install -r requirements.txt
```

### Dependencies

Key packages include:
- PyTorch 2.2.2
- CUDA 12.1
- NumPy, OpenCV, Pillow
- Matplotlib, seaborn (for visualization)
- pycocotools (for evaluation)

---

## 📊 Dataset

### TurbidDepth-Inst

We introduce **TurbidDepth-Inst**, a turbidity-aware RGB-D benchmark for underwater instance segmentation.

#### Dataset Statistics

| Split | Images | Instances | Categories |
|-------|--------|-----------|------------|
| Train | 4,819 | ~25,645 | 7 |
| Val | 847 | ~4,526 | 7 |
| **Total** | **5,666** | **30,171** | **7** |

#### Categories

- 🐟 Fish
- 🪨 Reefs
- 🌿 Aquatic plants
- 🚢 Wrecks/ruins
- 🤿 Human divers
- 🤖 Robots
- 🏖️ Sea-floor

### Download

```bash
# Download TurbidDepth-Inst dataset
# Coming soon: Direct download link will be provided upon paper acceptance
```

### Data Structure

```
TurbidDepth-Inst/
├── train/
│   ├── images/          # RGB images
│   ├── depth/           # Depth maps
│   └── annotations/     # Instance masks and labels
├── val/
│   ├── images/
│   ├── depth/
│   └── annotations/
└── annotations.json     # COCO-format annotations
```

---

## 🏋️ Training

### Basic Training

```bash
python train.py \
    --data config/turbiddepth.yaml \
    --cfg config/dreamnet.yaml \
    --batch-size 32 \
    --epochs 300 \
    --img-size 640 \
    --device 0
```

### Training Configuration

| Parameter | Value | Description |
|-----------|-------|-------------|
| Image size | 640×640 | Input resolution |
| Batch size | 32 | Training batch size |
| Epochs | 300 | Total training epochs |
| Optimizer | AdamW | Weight decay optimizer |
| Learning rate | 0.001 | Initial learning rate |
| Weight decay | 0.0005 | L2 regularization |
| Momentum | 0.937 | SGD momentum |


## 📝 Citation

If you find this work useful for your research, please consider citing:

```bibtex
@article{dreamnet2026,
  title={DREAM-Net: A Depth-Reliable and Efficient Attention-guided Multimodal Network for RGB-D Underwater Instance Segmentation},
  author={Anonymous},
  journal={arXiv preprint},
  year={2026}
}
```

---


## 📧 Contact

For questions or collaboration opportunities, please contact:

- **Email**: [3568388737qq.com](mailto:your_email@example.com)
- **Issues**: Please open an issue on GitHub for bug reports or feature requests

---

## 🔄 Updates

- **[2026-06]** Initial release of DREAM-Net code and TurbidDepth-Inst dataset
- **[2026-06]** Paper submitted for review

---

<div align="center">

**⭐ If you find this project helpful, please consider giving it a star! ⭐**

</div>
