# Classical Image-Processing Pipeline for Skin Lesion Analysis

An end-to-end computer-vision pipeline for dermoscopic images, built only from **classical image processing and lightweight models**: hair removal, lesion segmentation, hand-crafted colour/texture features and a small tree-based classifier (benign vs. melanoma). No deep network is used, so every stage can be inspected and its errors traced.

The goal is to show the whole pipeline and how errors move through it, not to compete with modern methods. Segmentation works reasonably well (test Jaccard 0.68), while **the final classifier is only slightly better than chance** (balanced accuracy 58%). The [results](#results) look at why.

> Course project, not a diagnostic tool. Do not use it for medical decisions.

Final project for *Tratamiento de Imágenes por Computadora* (Image Processing), Facultad de Ingeniería, Universidad de la República (Uruguay), 2023. Authors: **Pedro Pertusso** and **Mauricio Olivera**.

<p align="center"><img src="assets/pipeline.png" width="720" alt="Pipeline: preprocessing, segmentation, feature extraction, classification"></p>

## Pipeline

| Stage | What it does |
|---|---|
| **Preprocessing** | Hair removal with a DullRazor-style filter (black-hat morphology + inpainting). |
| **Segmentation** | Classical, non-learned algorithm: Otsu thresholding, morphological erosion/dilation, and selection of the connected component closest to the image centre. Six parameters tuned by grid search to maximize the Jaccard index. |
| **Features** | Colour moments, histogram descriptors, GLCM texture, LBP, and ABCD-inspired colour markers (black, red, blue-grey, white, …), computed inside the segmented lesion after illumination estimation (grey-edge). |
| **Classification** | Random Forest and XGBoost, tuned with `GridSearchCV`, with decision-threshold selection from precision/recall curves and class weighting to penalize false negatives. |

<p align="center"><img src="assets/segmentation_example.png" width="640" alt="Segmentation example"></p>

## Results

Data: 1,735 images from the [ISIC 2017](https://challenge.isic-archive.com/data/#2017) challenge, in a stratified split of 1,031 train / 183 validation / 521 test (about 20% melanoma), plus a small ISIC 2018 subset of 51 images.

**Segmentation (mean Jaccard index)**

| Train | Validation | Test | ISIC-2018 subset |
|---|---|---|---|
| 0.701 | 0.704 | 0.680 | 0.870 |

The ISIC 2018 subset was selected to contain fewer difficult images and was also looked at while comparing models, so its score is not an independent estimate. The test column is the one to trust.

**Classification on the test set** (417 benign / 104 malignant), final model vs. a *reference* model trained on features extracted from the ground-truth masks:

| Model | Recall (melanoma) | Specificity | Precision | Balanced accuracy | False negatives | False positives |
|---|---:|---:|---:|---:|---:|---:|
| Final (own segmentation) | 76.9% (80/104) | 39.3% (164/417) | 24.0% | 58.1% | 24 | 253 |
| Reference (ground-truth masks) | 72.1% (75/104) | 56.6% (236/417) | 29.3% | 64.4% | 29 | 181 |
| Chance level | – | – | 20.0% | 50.0% | – | – |

<p align="center"><img src="assets/confusion_matrices_test.png" width="720" alt="Test confusion matrices"></p>

### What the results show

- **The threshold favours recall.** Missing a melanoma costs far more than a false alarm, so the decision threshold was set low. Even so, 61% of benign lesions are flagged, which is far too many for real use.
- **Segmentation is part of the problem.** Some images are segmented very badly (Jaccard ≈ 0), which adds noise to the features. Using ground-truth masks raises balanced accuracy from 58% to 64%.
- **It is not the whole problem.** Even with ground-truth masks the classifier stays weak, which points to the features and the classifier. The features describe colour and texture, but not asymmetry, border or size, which the ABCD rule also relies on.

### Possible next steps

- Add shape, border and symmetry features.
- Replace the segmentation with a U-Net, and compare the classifier with a pretrained CNN or ViT on the same split.
- Report threshold-independent metrics such as ROC-AUC.

## Repository structure

```
├── notebooks/            Pipeline notebooks, in execution order
│   ├── 01_train_val_test_split.ipynb      (illustrative: requires the full ISIC-2017 data)
│   ├── 02_preprocessing_hair_removal.ipynb
│   ├── 03_segmentation.ipynb
│   ├── 04_feature_extraction.ipynb
│   └── 05_classification.ipynb
├── src/skin_lesions/     Feature-extraction functions used by the notebooks
├── models/               Trained models (final + reference), loaded with joblib
├── data/
│   ├── features/         Pre-computed feature tables
│   └── Subconjunto_2018/ Extra evaluation images/masks (not tracked, see its README)
├── website/              Source of the project report (Pelican static site, in Spanish)
└── assets/               Images used in this README
```

## Data & attribution

Images come from the ISIC Archive challenges. According to the [ISIC challenge data page](https://challenge.isic-archive.com/data/), the 2017 data is released under CC-0 and the 2018 data under CC-BY-NC (non-commercial, with attribution). Example images and figures derived from them in this repository remain under those terms.

- ISIC 2017: Codella et al., "Skin Lesion Analysis Toward Melanoma Detection: A Challenge at the 2017 International Symposium on Biomedical Imaging (ISBI), Hosted by the International Skin Imaging Collaboration (ISIC)", [arXiv:1710.05006](https://arxiv.org/abs/1710.05006).
- ISIC 2018: Codella et al., "Skin Lesion Analysis Toward Melanoma Detection 2018: A Challenge Hosted by the International Skin Imaging Collaboration (ISIC)", [arXiv:1902.03368](https://arxiv.org/abs/1902.03368); Tschandl et al., "The HAM10000 dataset, a large collection of multi-source dermatoscopic images of common pigmented skin lesions", *Scientific Data* 5, 180161 (2018), [doi:10.1038/sdata.2018.161](https://doi.org/10.1038/sdata.2018.161).
