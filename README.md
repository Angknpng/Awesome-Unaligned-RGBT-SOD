# Awesome Unaligned RGB-T SOD

A curated list of papers, code, and benchmarks for **salient object detection from RGB and thermal images without precise registration**.

[General methods](#general-methods) · [UAV / AAV](#uav--aav) · [Preprints](#preprints) · [Benchmarks](#benchmarks) · [Track new papers](#track-new-papers)

> **Scope** Alignment-free describes the input requirement. Methods that estimate alignment internally are included. Aerial papers must address misregistration and predict saliency masks. Bounding-box detection and tracking are outside the scope.

## General methods

| Venue | Method | Paper | Resources |
| :--- | :--- | :--- | :--- |
| AAAI 2027 | ATR | [Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection](https://arxiv.org/abs/2612.28143) | [Project](https://github.com/Angknpng/ATR) |
| CVPR 2026 | UMFNet | [Uncertainty-Aware Modality Fusion for Unaligned RGB-T Salient Object Detection](https://arxiv.org/abs/2612.00898) | [Code](https://github.com/zitalk/UMFNet) |
| AAAI 2026 | TPS-SCL | [Breaking Alignment Barriers: TPS-Driven Semantic Correlation Learning for Alignment-Free RGB-T Salient Object Detection](https://doi.org/10.1609/aaai.v40i6.42492) | [Code](https://github.com/LiHao-XUPT/TPS-SCL) |
| Neurocomputing 2026 | SFC-Net | [SFC-net: A Spatial Frequency-Inspired Feature Collaborative Alignment and Fusion Network for Weakly Aligned RGB-T Salient Object Detection](https://doi.org/10.1016/j.neucom.2026.134441) | [Code](https://github.com/jubo-neu/SFC-Net) |
| AAAI 2025 | PCNet | [Alignment-Free RGB-T Salient Object Detection: A Large-Scale Dataset and Progressive Correlation Network](https://arxiv.org/abs/2412.14576) | [Code](https://github.com/Angknpng/PCNet) |
| IEEE TMM 2024 | SACNet | [Alignment-Free RGBT Salient Object Detection: Semantics-Guided Asymmetric Correlation Network and a Unified Benchmark](https://arxiv.org/abs/2406.00917) | [Code](https://github.com/Angknpng/SACNet) |
| IEEE TIP 2022 | DCNet | [Weakly Alignment-Free RGBT Salient Object Detection With Deep Correlation Network](https://doi.org/10.1109/TIP.2022.3176540) | [Code](https://github.com/lz118/Deep-Correlation-Network) |

## UAV / AAV

| Venue | Method | Paper | Resources |
| :--- | :--- | :--- | :--- |
| IEEE TGRS 2025 | AlignSal | [Efficient Fourier Filtering Network With Contrastive Learning for AAV-Based Unaligned Bimodal Salient Object Detection](https://doi.org/10.1109/TGRS.2025.3562562) | [Code](https://github.com/JoshuaLPF/AlignSal) |
| IEEE TGRS 2023 | MROS | [Modality Registration and Object Search Framework for UAV-Based Unregistered RGB-T Image Salient Object Detection](https://doi.org/10.1109/TGRS.2023.3332179) | [Data](https://github.com/VDT-2048/UAV-RGB-T-2400) |

## Preprints

| Date | Method | Paper | Resources |
| :--- | :--- | :--- | :--- |
| Sep 2026 | S2A | [S2A: Semantic-to-Spatial Alignment for Alignment-Free RGB-T Salient Object Detection](https://arxiv.org/abs/2609.27413) | — |

## Benchmarks

| Dataset | Setting | What to look for |
| :--- | :--- | :--- |
| [UVT20K](https://github.com/Angknpng/PCNet#dataset) | Unaligned · 20,000 pairs | Saliency masks, edges, scribbles, and challenge attributes across 407 scenes. |
| [UVT2000](https://github.com/Angknpng/SACNet#the-proposed-unaligned-rgbt-salient-object-detection-dataset) | Unaligned · 2,000 pairs | Real-world RGB and thermal pairs captured without precise registration. |
| [UAV RGB-T 2400](https://github.com/VDT-2048/UAV-RGB-T-2400#download-dataset) | Aerial · 2,400 pairs | Challenge subsets for small objects, multiple objects, and other aerial conditions. Some pairs retain temporal offsets. |
| [Un-VT series](https://github.com/lz118/Deep-Correlation-Network#unaligned-dataset) | Weakly aligned | Unaligned variants of VT821, VT1000, and VT5000. Report each separately from its aligned counterpart. |

## Track new papers

🔎 [Latest arXiv submissions](https://arxiv.org/search/?query=%28%22RGB-T%22+OR+RGBT+OR+%22RGB-thermal%22%29+AND+%28salient+OR+saliency%29&searchtype=all&order=-announced_date_first) · [Google Scholar · alignment](https://scholar.google.com/scholar?q=%22salient+object+detection%22+%28%22RGB-T%22+OR+RGBT%29+%28unaligned+OR+%22alignment-free%22+OR+%22weakly+aligned%22%29) · [Google Scholar · aerial](https://scholar.google.com/scholar?q=%22salient+object+detection%22+%28UAV+OR+AAV%29+%28%22RGB-T%22+OR+RGBT+OR+bimodal%29)

Venue coverage follows [SOD-CNNs-based-code-summary](https://github.com/jiwei0921/SOD-CNNs-based-code-summary-). Conference years refer to the meeting year. Preprints move to the main tables upon acceptance.

**Contributions welcome.** Open an issue or pull request with the paper URL, venue, year, and official resources. Include the evaluation dataset if the title does not specify the alignment setting.

_Last reviewed · 2026-12-23_
