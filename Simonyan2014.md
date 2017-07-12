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
* Technique of using gradient descent on the image space to maximize a feature map's activation has been used before.
  * [Erhan2009](Erhan2009)
  * Deep Belief Network (DBN) [Hinton2006](Hinton2006)
  * Deep unsurpervised auto-encoder [Le2012](Le2012)
  * ConvNet (and DeconvNet) [Zeiler2014](Zeiler2014)
* Trained on ImageNet ILSVRC-2013 dataset (1.2M training images labelled into 1000 classes).
* Network similar to [AlexNet](Krizhevsky2012)
  * Less wide
  * used additional image jittering based on zeroing-out random parts of an image
  * conv64-conv256-conv256-conv256-conv256-full4096-full4096-full1000
* Use L2-regularization on image (\lambda||I||^2_2)
* ConvNet trained on the zero-centered image data. Thus, image was initialized with zero image and the training set mean image was added to the result.
* Optimze S_c, not the normalized output of the softmax layer, P_c. This is because minimizing the other classes will result in a high P_c, no matter what S_c is.
* Saliency Map
  * "Given an image *I_0*, a class *c*, and a classification ConvNet with teh class score function *S_c(I)*, we would like to rank the pixels of *I_0* based on their influence on the score *S_c(I_0)*."
  * "approximate *S_C(I)* with a linear function in the neighbourhood of *I_0* by computing the first-order Taylor expansion *S_C\approx\omega^TI+b*, where \omega is the derivative of *S_c* with respect to the image *I* at the point (image) *I_0*."
  * This is the "class score derivative" and described in [Ciresan2012](Ciresan2012) and used in [Baehrens2010](Baehrens2010).
  * \omega must be rearranged to create saliency map.
  * Requires a single back-propagation pass.
* [GraphCut](Boykov2001) was used with saliency map as an input to the foreground model to segment more than just "the most discriminative part of an object."
* Visualize neuron in fully connected layer, not convolutional layer.
* Shows that [DeconvNet](Zeiler2014) is similar to gradient method. (Need to understand math perfectly for both approaches!!)

## Important references
* Other implementations of this gradient method
  * [Erhan2009](Erhan2009)
  * Deep Belief Network (DBN) [Hinton2006](Hinton2006)
  * Deep unsurpervised auto-encoder [Le2012](Le2012)
* DeconvNet
  * ConvNet (and DeconvNet) [Zeiler2014](Zeiler2014)
* Calculating "class score derivative"
  * [Ciresan2012](Ciresan2012)
  * [Baehrens2010](Baehrens2010)