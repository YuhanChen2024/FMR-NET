<div align="center">

# 🔥🔥 [MMS 2024] FMR-Net: A Fast Multi-scale Residual Network for Low-light Image Enhancement

**Yuhan Chen · Ge Zhu · Xianquan Wang · Yuhuai Shen**

*Multimedia Systems (Springer), 2024*

[![Paper](https://img.shields.io/badge/Paper-Multimedia%20Systems-1f6feb?style=flat-square)](https://link.springer.com/article/10.1007/s00530-023-01252-1)
[![DOI](https://img.shields.io/badge/DOI-10.1007%2Fs00530--023--01252--1-orange?style=flat-square)](https://doi.org/10.1007/s00530-023-01252-1)
[![Params](https://img.shields.io/badge/Params-0.014M-success?style=flat-square)](#-highlights)
[![Maintained](https://img.shields.io/badge/Maintained-yes-brightgreen?style=flat-square)](#-maintenance)
[![Stars](https://img.shields.io/github/stars/YuhanChen2024/FMR-NET?style=flat-square)](https://github.com/YuhanChen2024/FMR-NET/stargazers)

</div>

---

## 📢 News

| Date | Update |
| :--- | :--- |
| **2026** | 🚀 **Our new work is online!** *UltraFast-LiNET: Light-weight multi-scale shift convolutional network for real-time low-light image enhancement* has been accepted by **Optics & Laser Technology**. → [Paper](https://www.sciencedirect.com/science/article/pii/S0030399226013733) · [Code](https://github.com/YuhanChen2024/UltraFast-LiNET) |
| **Ongoing** | ✅ **This repository is still actively maintained.** Issues and pull requests are welcome — we keep fixing bugs, improving docs, and releasing weights. See [Maintenance](#-maintenance). |
| **2024** | 📄 FMR-Net published in *Multimedia Systems*, vol. 30, no. 2, p. 73. |

---

## ✨ Highlights

- 🪶 **Extremely light-weight backbone** — only **0.014M** parameters, built by stacking highly optimized residual blocks with a branched structure.
- ⚡ **Plug-and-play Fast Multi-scale Residual Block (FMRB)** — designed for efficient feature extraction and inference acceleration; can be dropped into other pipelines.
- 🌗 **Balanced enhancement** — raises brightness while preserving contrast and significant image details, avoiding the feature loss common in prior methods.
- 🏆 **Strong results** — superior performance on both subjective visual comparison and objective image-quality metrics against existing methods.

---

## 📚 Resources

| Resource | Link |
| :--- | :--- |
| 📄 Paper (FMR-Net) | [Springer · Multimedia Systems](https://link.springer.com/article/10.1007/s00530-023-01252-1) |
| 🌙 Dataset — LOL | [BMVC 2018 project page](https://daooshee.github.io/BMVC2018website/) |
| 🖼️ Dataset — MIT-Adobe FiveK | [MIT CSAIL](https://data.csail.mit.edu/graphics/fivek/) |
| 🧠 Pretrained — LOL | `train_result/LOL/Net_weight.pkl` |
| 🧠 Pretrained — LOL & FiveK | `train_result/LOL&FiveK/Net_weight.pkl` |
| 🧠 Pretrained — FiveK | `train_result/FiveK/Net_weight.pkl` |

---

## 🔍 Introduction

<p align="center">
  <img src="imgs/1.png" alt="FMR-Net architecture" width="1000"/>
</p>

Low-light image enhancement aims to solve the problem of poor contrast and low brightness of images captured in low-light environments. Although many enhancement algorithms have been proposed, they still suffer from the loss of significant features in the enhanced image, inadequate brightness improvement, and a large number of algorithm-specific parameters.

To address these issues, we propose a **Fast Multi-scale Residual Network (FMR-Net)**. By superimposing highly optimized residual blocks and designing branching structures, we build a light-weight backbone with only **0.014M** parameters. We further design a **plug-and-play fast multi-scale residual block** for image feature extraction and inference acceleration. Extensive experiments show that FMR-Net improves brightness while maintaining the contrast of low-light images with a very small parameter budget, and achieves superior performance in both subjective visual tests and image-quality tests compared with existing methods.

---

## 🚀 Getting Started

### 1. Directory structure

Organize each dataset as follows:

```text
dataset_XXX/
├── high
│   └── high
│       ├── 1.jpg
│       ├── 2.jpg
│       └── ....jpg
└── low
    └── low
        ├── 1.jpg
        ├── 2.jpg
        └── ....jpg
```

### 2. Installation

```bash
git clone --recursive https://github.com/YuhanChen2024/FMR-NET
cd FMR-NET
# git submodule update --init --recursive
```

Create the environment (example with conda):

```bash
conda create -n FMR-NET python=3.11
conda activate FMR-NET

# use the CUDA version that matches your system
conda install pytorch torchvision pytorch-cuda=12.1 -c pytorch -c nvidia

pip install opencv-python kornia pytorch_msssim matplotlib pillow scikit-image scipy
```

### 3. Train

```bash
python train.py
```

### 4. Test

```bash
python test.py
```

---

## 📊 Results on Low-light Image Enhancement

<p align="center">
  <img src="imgs/2.png" alt="Qualitative results" width="1000"/>
</p>

---

## 🔗 Related Work

### UltraFast-LiNET (Optics & Laser Technology, 2026)

> *Light-weight multi-scale shift convolutional network for **real-time** low-light image enhancement.*

Our follow-up work pushes the efficiency–quality trade-off further with multi-scale **shift convolution**, targeting real-time deployment.

[![Paper](https://img.shields.io/badge/Paper-Optics%20%26%20Laser%20Technology-1f6feb?style=flat-square)](https://www.sciencedirect.com/science/article/pii/S0030399226013733)
[![Code](https://img.shields.io/badge/Code-UltraFast--LiNET-181717?style=flat-square&logo=github)](https://github.com/YuhanChen2024/UltraFast-LiNET)

---

## 🛠️ Maintenance

**This repository is still under active maintenance.** We continue to:

- fix reported bugs and improve reproducibility,
- extend documentation and usage examples,
- release / refresh pretrained weights.

If you run into a problem or have a feature request, please [open an issue](https://github.com/YuhanChen2024/FMR-NET/issues) or submit a pull request — contributions are welcome.

---

## 📖 Citations

If you find this project helpful, please consider citing our work:

```bibtex
@article{chen2024fmr,
  title   = {FMR-Net: a fast multi-scale residual network for low-light image enhancement},
  author  = {Chen, Yuhan and Zhu, Ge and Wang, Xianquan and Shen, Yuhuai},
  journal = {Multimedia Systems},
  volume  = {30},
  number  = {2},
  pages   = {73},
  year    = {2024},
  publisher = {Springer},
  doi     = {10.1007/s00530-023-01252-1}
}
```

```bibtex
@article{chen2026ultrafast,
  title   = {UltraFast-LiNET: Light-weight multi-scale shift convolutional network for real-time low-light image enhancement},
  author  = {Chen, Yuhan and Shi, Yu and Li, Gang and Bai, Ge and Yu, Wei and Fang, Yi and Li, Ke},
  journal = {Optics \& Laser Technology},
  volume  = {204},
  pages   = {116022},
  year    = {2026},
  publisher = {Elsevier}
}
```

---
## Contact

For questions or collaboration, please open an issue or contact
[Yuhan Chen](cyh1217552389@gmail.com).

## 🙏 Acknowledgements

Thanks to the authors of the **LOL** and **MIT-Adobe FiveK** datasets for making their data publicly available, and to everyone who has starred, forked, or reported issues on this repository.

<div align="center">

⭐ **If this project helps your research, a star would mean a lot!** ⭐


</div>
