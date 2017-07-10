# Convolutional Neural Network-based Place Recognition
## Zetao Chen, Obadiah Lam, Adam Jacobson, and Michael Milford
### Proceedings of Australasian Conference on Robotics and Automation (ACRA 2014), 2014, Melbourne, Australia
[link to paper](http://www.araa.asn.au/acra/acra2014/papers/pap114.pdf) and [arXiv](http://arxiv.org/abs/1411.1509)

## Abstract
Recently Convolutional Neural Networks (CNNs) have been shown to achieve state-of-the-art performance on various classification tasks. In this paper, we present for the first time a place recognition technique based on CNN models, by combining the powerful features learnt by CNNs with a spatial and sequential filter. Applying the system to a 70 km benchmark place recognition dataset we achieve a 75% increase in recall at 100% precision, significantly outperforming all previous state of the art techniques. We also conduct a comprehensive performance comparison of the utility of features from all 21 layers for place recognition, both for the benchmark dataset and for a second dataset with more significant viewpoint changes.

## Overview
* "We present a deep learning-based place recognition algorithm that compares the response of feature layers from a CNN trained on ImageNet and methods for filtering the subsequent place recognition hypothesis."

## Notes
* Use [Overfeat pre-trained CNN](Sermanet2013) on supervised ImageNet 2012 dataset (1.2 million images, 1000 classes).
* Matches new photos to previous pictures (essentially image retrieval). So, place recognition can happen, but not new map making?
* "Global images are unsuitable to effects such as partial occlusion, lighting change or perspective transformation [Deselaers2008](Deselaers2008)"
* Mid-level network features found best for image retrieval in [Babenko2014](Babenko2014)
* 5 convolution layers and 3 fully connected layers. pooling and ReLUs as well.
* Feature vectors are activation levels of a layer.
* The strongest place match hypothesis is the training image with the smallest Euclidean distance in feature vector space.
* Training images are listed consecutively in confusion matrix and constraint is made that place match hypotheses "... must occur in close indices in the confusion matrix" to ensure spatial proximity.
* Sequential filter applies a velocity model to the confusion matrix by looking at the slop of the line connecting current guess and best match (I think?)
* Images converted to greyscale and histogram normalized to reduced the effect of illumination variations.
* Max recall rate @ 100% precision is 85.7% using layers 9 or 10. (layer or stage 3, I believe).
* For higher viewpoint invariance, later feature layers become better. (This makes sense.)

## Important references
* Comparison between CNN features and SIFT [Fischer2014](Fisher2014) merged with [Dosovitskiy2015](Dosovitskiy2015)