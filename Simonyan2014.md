# Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps
## Karen Simonyan, Andrea Vedaldi, and Andrew Zisserman
### International Conference on Learning Representations (ICRL), 2014, Banff, Canada
[arXiv](https://arxiv.org/abs/1312.6034)

## Abstract
This paper addresses the visualisation of image classification models, learnt using deep Convolutional Networks (ConvNets). We consider two visualisation techniques, based on computing the gradient of the class score with respect to the input image. The first one generates an image, which maximises the class score [Erhan et al., 2009], thus visualising the notion of the class, captured by a ConvNet. The second technique computes a class saliency map, specific to a given image and class. We show that such maps can be employed for weakly supervised object segmentation using classification ConvNets. Finally, we establish the connection between the gradient-based ConvNet visualisation methods and deconvolutional networks [Zeiler et al., 2013].

## Overview
* Two visualization techniques based on computing the gradient of the class score with respect to the input image. (Is this similar to google's deep dream image generator? -MAK)
  1. Generate image that maximizes class score.
  2. Compute "class saliency map" for given image and class, which can be used for segmentation.
  3. Establish connection between this gradient method and "deconvolutional" networks of [Zeiler2014a](Zeiler2014a)

## Notes


## Important references
