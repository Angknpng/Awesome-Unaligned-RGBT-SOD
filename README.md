# Awesome Unaligned RGB-T SOD

A curated list of papers, code, and benchmarks for **salient object detection from RGB and thermal images without precise registration**.

[General methods](#general-methods) · [UAV / AAV](#uav--aav) · [Preprints](#preprints) · [Benchmarks](#benchmarks) · [Track new papers](#track-new-papers)

> **Scope** Alignment-free describes the input requirement. Methods that estimate alignment internally are included. Aerial papers must address misregistration and predict saliency masks. Bounding-box detection and tracking are outside the scope.

## General methods

| Venue | Method | Paper | Code |
| :--- | :--- | :--- | :--- |
| AAAI 2027 | ATR | [Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection](https://arxiv.org/abs/2612.28143) | [Code](https://github.com/Angknpng/ATR) |
| CVPR 2026 | UMFNet | [Uncertainty-Aware Modality Fusion for Unaligned RGB-T Salient Object Detection](https://arxiv.org/abs/2612.00898) | [Code](https://github.com/zitalk/UMFNet) |
| IJCAI 2026 | G-SalAlignMamba | [G-SalAlignMamba: Geometry-Aware Vision Mamba for Dual-Modal Salient Object Detection](https://ijcai.org/proceedings/2026/123) | — |
| AAAI 2026 | TPS-SCL | [Breaking Alignment Barriers: TPS-Driven Semantic Correlation Learning for Alignment-Free RGB-T Salient Object Detection](https://doi.org/10.1609/aaai.v40i6.42492) | [Code](https://github.com/LiHao-XUPT/TPS-SCL) |
| IEEE TMM 2026 | SpecDiff | [SpecDiff: Reliability-Aware Spectral Priors with One-Step Diffusion for Alignment-free RGB-T Salient Object Detection](https://doi.org/10.1109/TMM.2026.3764045) | — |
| Neurocomputing 2026 | SFC-Net | [SFC-net: A Spatial Frequency-Inspired Feature Collaborative Alignment and Fusion Network for Weakly Aligned RGB-T Salient Object Detection](https://doi.org/10.1016/j.neucom.2026.134441) | [Code](https://github.com/jubo-neu/SFC-Net) |
| AAAI 2025 | PCNet | [Alignment-Free RGB-T Salient Object Detection: A Large-Scale Dataset and Progressive Correlation Network](https://arxiv.org/abs/2412.14576) | [Code](https://github.com/Angknpng/PCNet) |
| IEEE TMM 2024 | SACNet | [Alignment-Free RGBT Salient Object Detection: Semantics-Guided Asymmetric Correlation Network and a Unified Benchmark](https://arxiv.org/abs/2406.00917) | [Code](https://github.com/Angknpng/SACNet) |
| IEEE TIP 2022 | DCNet | [Weakly Alignment-Free RGBT Salient Object Detection With Deep Correlation Network](https://doi.org/10.1109/TIP.2022.3176540) | [Code](https://github.com/lz118/Deep-Correlation-Network) |

## UAV / AAV

| Venue | Method | Paper | Code |
| :--- | :--- | :--- | :--- |
| IEEE TGRS 2025 | AlignSal | [Efficient Fourier Filtering Network With Contrastive Learning for AAV-Based Unaligned Bimodal Salient Object Detection](https://doi.org/10.1109/TGRS.2025.3562562) | [Code](https://github.com/JoshuaLPF/AlignSal) |
| IEEE TIM 2025 | TCINet | [Three-Decoder Cross-Modal Interaction Network for Unregistered RGB-T Salient Object Detection](https://ieeexplore.ieee.org/document/10947101/) | [Code](https://github.com/zqiuqiu235/TCINet) |
| IEEE TGRS 2023 | MROS | [Modality Registration and Object Search Framework for UAV-Based Unregistered RGB-T Image Salient Object Detection](https://doi.org/10.1109/TGRS.2023.3332179) | [Code](https://github.com/VDT-2048/UAV-RGB-T-2400) |

## Preprints

| Date | Method | Paper | Code |
| :--- | :--- | :--- | :--- |
| Sep 2026 | S2A | [S2A: Semantic-to-Spatial Alignment for Alignment-Free RGB-T Salient Object Detection](https://arxiv.org/abs/2609.27413) | — |
| Sep 2026 | UCMIT | [Rethinking Unaligned RGB-T Dense Prediction as Cross-Modal Information Transport](https://openreview.net/forum?id=OHqdlezqWF) *(ICLR 2027 submission, withdrawn)* | — |

## Benchmarks

| Dataset | RGB-T pairs | Setting |
| :--- | ---: | :--- |
| [UVT20K](https://github.com/Angknpng/PCNet#dataset) | 20,000 | Unaligned |
| [UVT2000](https://github.com/Angknpng/SACNet#the-proposed-unaligned-rgbt-salient-object-detection-dataset) | 2,000 | Unaligned |
| [UAV RGB-T 2400](https://github.com/VDT-2048/UAV-RGB-T-2400#download-dataset) | 2,400 | Unregistered, aerial |
| [Un-VT5000](https://github.com/lz118/Deep-Correlation-Network#unaligned-dataset) | 5,000 | Weakly aligned |
| [Un-VT1000](https://github.com/lz118/Deep-Correlation-Network#unaligned-dataset) | 1,000 | Weakly aligned |
| [Un-VT821](https://github.com/lz118/Deep-Correlation-Network#unaligned-dataset) | 821 | Weakly aligned |

## Track new papers

🔎 [arXiv · Latest](https://arxiv.org/search/?query=%28%22RGB-T%22+OR+RGBT+OR+%22RGB-thermal%22%29+AND+%28salient+OR+saliency%29&searchtype=all&order=-announced_date_first) · [Scholar · Alignment](https://scholar.google.com/scholar?q=%22salient+object+detection%22+%28%22RGB-T%22+OR+RGBT%29+%28unaligned+OR+%22alignment-free%22+OR+%22weakly+aligned%22+OR+unregistered+OR+misaligned%29) · [Scholar · UAV / AAV](https://scholar.google.com/scholar?q=%22salient+object+detection%22+%28UAV+OR+AAV%29+%28%22RGB-T%22+OR+RGBT+OR+bimodal%29)
