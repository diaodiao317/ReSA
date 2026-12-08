# ReSA

**ReSA: Semantic-Potential-Guided Evidence Reconstruction for Weakly Supervised Semantic Segmentation**

Accepted at AAAI-27.

## Overview

Image-level labels tell us which object classes appear in an image. Class activation maps (CAMs) give spatial clues, but often highlight only the regions most useful for classification. ReSA treats these responses as incomplete class evidence. It uses frozen CLIP patch–text compatibility as a semantic cost to guide where evidence can be added and penalize unreliable assignments. A lightweight dense predictor learns from the reconstructed evidence to generate pseudo-masks for training a segmentation model.

## Results

### Semantic segmentation

| Model | PASCAL VOC 2012 val | PASCAL VOC 2012 test | MS COCO 2014 val |
| --- | ---: | ---: | ---: |
| ReSA (ResNet-101) | 75.2 | 75.3 | 47.2 |
| ReSA (ViT-B) | 80.7 | 80.5 | 51.4 |

### Pseudo-mask quality

| Method | PASCAL VOC 2012 train | MS COCO 2014 train |
| --- | ---: | ---: |
| ReSA | 81.4 | 53.0 |

All results are mIoU (%) as reported in the paper.

## Code release

The code is being organized for release. We will publish it here after rerunning the experiments and verifying the reproduction instructions.
