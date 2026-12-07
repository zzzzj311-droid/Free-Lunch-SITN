<div align="center">

# Free-Lunch Augmentation by Revisiting Diffusion-Based Data Generation for Cross-Domain Few-Shot Object Detection (ECCV 2026)

[![ECCV 2026](https://img.shields.io/badge/ECCV-2026-blue.svg)](https://eccv.ecva.net/)
[![Paper](https://img.shields.io/badge/Paper-PDF-red.svg)](#)
[![arXiv](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**[Zijian Zhuang](mailto:zhuangzijian@hust.edu.cn)<sup>†</sup>, [Yixiong Zou](mailto:yixiongz@hust.edu.cn)<sup>†*</sup>, [Yuhua Li](mailto:idcliyuhua@hust.edu.cn), [Ruixuan Li](mailto:rxli@hust.edu.cn)**

School of Computer Science and Technology, Huazhong University of Science and Technology (HUST), China

<sup>†</sup> Equal contribution &nbsp;&nbsp; <sup>*</sup> Corresponding author

</div>

---

## News
- **[2026]** Our paper is accepted to **ECCV 2026**!
- **[2026]** Code repository is initialized. Full code and generated dataset instructions will be released soon.

---

## Overview

Cross-Domain Few-Shot Object Detection (**CDFSOD**) aims to transfer knowledge from data-rich generic domains (e.g., COCO) to data-scarce expert domains (e.g., medical, remote sensing, underwater, industrial) using only a few labeled samples (1/5/10-shot).

While directly synthesizing training data via pre-trained diffusion models is a natural solution to data scarcity, we find that existing diffusion methods fail under large domain gaps—often performing **worse** than using only the original images. To address this, we decompose the domain gap into:
1. **Visual Gap**: Diffusion models struggle to distinguish noise from useful visual cues on expert domains. We mitigate this by applying **tailored (weakened) noise** during the forward diffusion process.
2. **Semantic Gap**: Unseen target-domain categories mainly reside in the foreground, whereas backgrounds are much more transferable across domains. We circumvent unknown foreground semantics via **background inpainting**.

Based on these insights, we propose **SITN (Selective Inpainting with Tailored Noise)**—a **training-free**, **plug-and-play**, and **efficient** (0.02s–1.5s/image via DDIM) data synthesis framework:
- **Generation Module**: Extracts textual descriptions via an LLM, constructs masks from ground-truth bounding boxes, and performs both foreground and background inpainting with tailored noise levels (requiring no re-annotation).
- **Selection Module**: Filters synthesized candidates using a pre-trained RPN and top-$k$ IoU selection to retain high-quality augmented samples for target-domain fine-tuning.

> *(Optional: Add your framework figure here, e.g., `![Framework](assets/framework.png)`)*

---

## Key Highlights

- **Training-Free & Plug-and-Play**: Directly compatible with open-source diffusion models (e.g., Stable Diffusion v1.5/v2/v3, Nucleus-Image) and diverse detectors (CD-ViTO, GroundingDINO, ETS, GLIP, DE-ViT, ViTDeT, CDMM-FSOD).
- **High Efficiency**: Constrains generation to $\le 50$ DDIM steps with partial noise, taking only **0.02s–1.5s per image** (vs. 460s for DDPM / 300s–450s for SDEdit).
- **Strong Generalizability**: Achieves new **SOTA** across **6 CDFSOD benchmarks** (1/5/10-shot) and seamlessly extends to **4 CDFSS benchmarks** (Cross-Domain Few-Shot Segmentation) as well as occluded object detection.

---

## Main Results

### 1. Cross-Domain Few-Shot Object Detection (CDFSOD, mAP)

| Setting | Method | Backbone | ArTaxOr | Clipart1k | DIOR | DeepFish | NEU-DET | UODD | **Avg.** |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1-shot** | CD-ViTO | ViT-L/14 | 21.0 | 17.7 | 17.8 | 20.3 | 3.6 | 3.1 | 13.9 |
| | **CD-ViTO + SITN (Ours)** | ViT-L/14 | 26.7 | 22.3 | **19.8** | 22.1 | 5.4 | 5.6 | 17.0 |
| | ETS | Swin-B | 13.7 | 51.0 | 7.4 | 35.0 | 7.0 | 11.0 | 21.9 |
| | **ETS + SITN (Ours)** | Swin-B | 51.0 | 52.7 | 15.6 | **43.2** | **13.9** | 19.3 | 32.1 |
| | GroundingDINO | Swin-B | 20.0 | 57.6 | 8.0 | 34.3 | 7.2 | 17.1 | 24.0 |
| | **GroundingDINO + SITN (Ours)** | Swin-B | 52.3 | **59.0** | 16.5 | 41.3 | 13.6 | **22.8** | **34.3** |
| **5-shot** | CD-ViTO | ViT-L/14 | 47.9 | 41.1 | 26.9 | 22.3 | 11.4 | 6.8 | 26.1 |
| | **CD-ViTO + SITN (Ours)** | ViT-L/14 | 52.3 | 42.8 | 27.2 | 22.6 | 13.4 | 7.6 | 27.7 |
| | ETS | Swin-B | 33.0 | 58.4 | 12.8 | 42.1 | 9.2 | 19.3 | 29.1 |
| | **ETS + SITN (Ours)** | Swin-B | 63.2 | **61.1** | 22.2 | **51.1** | 15.1 | 27.4 | 40.0 |
| | GroundingDINO | Swin-B | 29.0 | 60.1 | 16.0 | 42.3 | 12.5 | 25.5 | 30.9 |
| | **GroundingDINO + SITN (Ours)** | Swin-B | 65.6 | **61.1** | 29.8 | 50.5 | 23.4 | **31.7** | **43.7** |
| **10-shot** | CD-ViTO | ViT-L/14 | 60.5 | 44.3 | 30.8 | 22.3 | 12.8 | 7.0 | 29.6 |
| | **CD-ViTO + SITN (Ours)** | ViT-L/14 | 61.4 | 46.5 | 31.9 | 23.6 | 15.2 | 9.3 | 31.3 |
| | ETS | Swin-B | 63.1 | 61.2 | 30.8 | 40.1 | 18.9 | 21.5 | 39.3 |
| | **ETS + SITN (Ours)** | Swin-B | **74.1** | 62.7 | 37.8 | 47.9 | 22.5 | 25.8 | 45.1 |
| | GroundingDINO | Swin-B | 62.8 | 62.3 | 24.1 | 39.3 | 16.3 | 25.1 | 38.1 |
| | **GroundingDINO + SITN (Ours)** | Swin-B | 69.4 | **65.2** | 32.6 | **53.5** | 24.6 | **34.8** | **46.9** |

### 2. Cross-Domain Few-Shot Segmentation (CDFSS, mIoU)

| Method | FSS-1000 | Deepglobe | ISIC | Chest X-ray | **Average** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| FPTrans | 80.7 | 38.4 | 48.6 | 80.9 | 62.2 |
| LoEC | 81.1 | 42.1 | 52.9 | 83.9 | 65.0 |
| **FPTrans + SITN (Ours)** | **84.5** | **43.8** | **53.4** | **84.9** | **66.7** |

---

## Installation

> **Note:** Update the Python/PyTorch versions and dependency file below to match your actual codebase.

```bash
git clone https://github.com/zzzzj311-droid/Free-Lunch-SITN.git
cd Free-Lunch-SITN

conda create -n sitn python=3.10 -y
conda activate sitn

# Install PyTorch (adjust CUDA version as needed)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Install dependencies
pip install -r requirements.txt
```

---

## Dataset Preparation

We follow the standard CDFSOD benchmark ([CD-ViTO](https://github.com/lovelyqian/CDFSOD-benchmark)) with COCO as the source domain and 6 target-domain datasets:
- **ArTaxOr**
- **Clipart1k**
- **DIOR**
- **DeepFish**
- **NEU-DET**
- **UODD**

Organize the datasets under `data/` (adjust paths according to your config):
```text
data/
├── ArTaxOr/
├── Clipart1k/
├── DIOR/
├── DeepFish/
├── NEU-DET/
└── UODD/
```

For CDFSS experiments, please prepare **FSS-1000**, **Deepglobe**, **ISIC**, and **Chest X-ray** following [FPTrans](https://github.com/Jarvis73/FPTrans).

---

## Usage

### Step 1: Semantic Description & Data Generation (Generation Module)
Generate prompts for support-set images and synthesize foreground/background inpainted samples with tailored noise:
```bash
# Example command (replace with your actual script and arguments)
python scripts/generate.py \
    --dataset ArTaxOr \
    --shot 1 \
    --model_id runwayml/stable-diffusion-v1-5 \
    --strength 0.3 \
    --output_dir outputs/generated
```

### Step 2: Sample Filtering (Selection Module)
Filter the generated samples using the pre-trained RPN and top-$k$ IoU selection:
```bash
# Example command (replace with your actual script and arguments)
python scripts/select.py \
    --dataset ArTaxOr \
    --shot 1 \
    --generated_dir outputs/generated \
    --output_dir outputs/selected
```

### Step 3: Target-Domain Fine-Tuning & Evaluation
Combine the selected augmented samples with the original support set and fine-tune the target detector (e.g., CD-ViTO, GroundingDINO, ETS):
```bash
# Example command (replace with your actual script and arguments)
bash scripts/train_eval.sh ArTaxOr 1
```

---

## Citation

If you find this work useful for your research, please consider citing our paper:

```bibtex
@inproceedings{zhuang2026freelunch,
  title={Free-Lunch Augmentation by Revisiting Diffusion-Based Data Generation for Cross-Domain Few-Shot Object Detection},
  author={Zhuang, Zijian and Zou, Yixiong and Li, Yuhua and Li, Ruixuan},
  booktitle={European Conference on Computer Vision (ECCV)},
  year={2026}
}
```

---

## Acknowledgements

This work is built upon [CD-ViTO](https://github.com/lovelyqian/CDFSOD-benchmark), [GroundingDINO](https://github.com/IDEA-Research/GroundingDINO), [FPTrans](https://github.com/Jarvis73/FPTrans), and [Diffusers](https://github.com/huggingface/diffusers). We thank the authors for their open-source contributions.

---

## Contact

For any questions, please open an issue or contact Zijian Zhuang (`zhuangzijian@hust.edu.cn`) or Yixiong Zou (`yixiongz@hust.edu.cn`).
