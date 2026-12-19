# SkyGuard · Sky-Object Detector

The vision part of **SkyGuard**, a graduation project at King Khalid University: a low-cost
platform that detects a small drone, recognises it, tracks it and warns an operator early.

The detector is a YOLOv8s model that tells **drones** from **birds, airplanes and helicopters**
in greyscale images. This repository shows its results. The code stays private while the
project continues (see [What is not here](#what-is-not-here)).

![Sample predictions on AOD-4 validation images](figures/sample_predictions.jpg)

## Results on the AOD-4 test split (2,241 images)

| Class | Precision | Recall | mAP@50 | mAP@50-95 |
| --- | --- | --- | --- | --- |
| Airplane | 96.3% | 95.7% | 98.1% | 73.2% |
| Bird | 95.6% | 95.9% | 97.4% | 71.8% |
| **Drone** | 95.1% | 90.6% | **94.4%** | 63.4% |
| Helicopter | 92.7% | 95.6% | 96.8% | 63.9% |
| **All** | 94.9% | 94.4% | **96.7%** | 68.1% |

**Read these numbers with care.** The test split comes from the same source videos as the
training images, so it is an optimistic estimate. On a small set of image series that were not
used in training (14 images, 42 objects, mostly birds) the model found 85.7% of the objects and
named 97.2% of the found ones correctly. Field tests with the team's own cameras come next.

| Precision-recall curve | Confusion matrix |
| --- | --- |
| ![Precision-recall curve on the test split](figures/pr_curve_test.png) | ![Normalised confusion matrix on the test split](figures/confusion_matrix_test.png) |

![Recall and class accuracy by object size on the test split](figures/recall_by_size.png)

## What is not here

SkyGuard is a team project that is still in progress, so this repository holds results only.
The training and evaluation code, the training settings, the trained weights and the data
pipeline are kept private. For an academic review, contact me on
[LinkedIn](https://www.linkedin.com/in/osama-alzedani).

## Dataset

AOD-4: Soni et al., "Introducing AOD 4: A dataset for air borne object detection",
*Data in Brief* 56 (2024) 110801, CC BY 4.0, doi:10.17632/cd5z895tr2.1. The sample images
above come from this dataset, with the model's boxes drawn on them.

## Team

SkyGuard is a six-student team project in Computer Engineering at King Khalid University.
This repository was prepared by Osama Alzedani (team lead) ·
[LinkedIn](https://www.linkedin.com/in/osama-alzedani)

© 2026 SkyGuard team. All rights reserved.
