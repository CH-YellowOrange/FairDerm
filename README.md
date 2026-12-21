# FairDerm: Auditing Skin-Tone Fairness of Dermatology Foundation Models Beyond Accuracy

Official code for **FairDerm** (IEEE EMBC 2027, under review).

Foundation models are increasingly used as frozen feature extractors in dermatology. FairDerm audits three of them ([MONET](https://huggingface.co/suinleelab/monet), [CLIP ViT-L/14](https://huggingface.co/openai/clip-vit-large-patch14) and [DINOv2 ViT-L/14](https://huggingface.co/facebook/dinov2-large)) across Fitzpatrick skin types I-II, III-IV and V-VI, and looks past pooled accuracy: at the operating point, under skin-tone shift, at confounders, and in the concept explanations.

## Findings

Fitzpatrick17k, 16,040 images of 109 diseases after cleaning, linear probes on frozen features, 5-fold cross-validation repeated 3 times.

- **No pooled accuracy gap, but this is partly an artifact.** With all skin tones in training, balanced accuracy on types V-VI is not lower than on types I-II. Dark-skin images come more often from the easier of the two source atlases; within the largest source the gap reverses to -3.8 balanced-accuracy points.
- **Skin-tone shift costs 7 to 10 points.** With size-matched training on a single skin-tone group, accuracy on another group drops by 7 to 10 points, also within a single image source.
- **The operating point hides a gap.** At one global threshold with 90% specificity, malignancy sensitivity is 6.5 points lower on types V-VI, although malignancy AUROC is not.
- **Concept explanations are less reliable on dark skin.** MONET zero-shot concept AUROC drops on types V-VI for color concepts: hyperpigmentation -18.0, erythema -14.9.

Fairness of foundation-model dermatology should therefore be audited at the operating point, under distribution shift, and in the explanations.

## Repository structure

```
FairDerm/
├── F01_data.ipynb                    # 1. cleaning, near-duplicate removal, synonym merge, skin-tone groups, folds -> data/meta.csv
├── F02_features.ipynb                # 2. frozen MONET / CLIP / DINOv2 image features and MONET concept scores -> data/features/
├── F03_fairness.ipynb                # 3. group performance, size-matched skin-tone shift, paired bootstrap
├── F04_confounders_concepts.ipynb    # 4. image source, case mix, operating point, concept reliability
├── data/                             # generated: meta.csv, summary.json, skincon_concepts.csv, features/ (not tracked)
├── results/                          # generated: CSV, LaTeX tables, summaries (large .npz/.npy files are not tracked)
└── figures/                          # generated figures (PDF + PNG)
```

Run the notebooks in order. `data/` is also the shared input of the follow-up repositories (EquiDerm, ToneCon, DermDefer), which read it as `../FairDerm/data`.

## Data preparation

From the 16,577 Fitzpatrick17k images, F01 removes 291 without skin type, 17 marked as wrongly labeled, and near-duplicates found by perceptual hashing (229 images; clusters with conflicting labels are removed entirely), and merges five synonymous labels. This leaves 16,040 images:

| Group | Images |
|---|---|
| Types I-II | 7,767 |
| Types III-IV | 6,081 |
| Types V-VI | 2,192 |

Diagnoses are evaluated on the three-partition label (benign, malignant, non-neoplastic). Concept labels come from SkinCon (48 concepts).

## Requirements

```bash
conda create -n skin311 python=3.11 -y && conda activate skin311
pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

Tested on a single NVIDIA GTX 1080 Ti (11 GB). Feature extraction (F02) is the only step that reads images.

## Data and expected layout

No images or annotations are redistributed here. Request [Fitzpatrick17k](https://github.com/mattgroh/fitzpatrick17k) and [SkinCon](https://skincon-dataset.github.io/) from their authors, and download the three encoders from Hugging Face.

```
skin/
├── dataset/                     # images/, fitzpatrick17k.csv, image.csv (SkinCon)
├── models/                      # monet, clip-vit-large-patch14, dinov2-large
└── FairDerm/                    # this repository
```

## Citation

```bibtex
@inproceedings{huang2027fairderm,
  title     = {FairDerm: Auditing Skin-Tone Fairness of Dermatology Foundation Models Beyond Accuracy},
  author    = {Huang, Cheng and Li, Yanmei and Hao, Zongbo and Chen, Anlong and Wang, Xiangxiang and Fan, Manping and Yu, Yongbin and Lin, Mao},
  booktitle = {Under review},
  year      = {2027}
}
```

## License

Code is released for research use. The datasets and pretrained encoders keep their own licenses.
