# Adaptive Deconvolutional Networks for Mid and High Level Feature Learning
## Matthew D. Zeiler, Graham W. Taylor and Rob Fergus
### Computer Vision (ICCV), 2011 IEEE International Conference on, 2011, Barcelona, Spain
[link to paper](http://ieeexplore.ieee.org/abstract/document/6126474/)

## Abstract
We present a hierarchical model that learns image decompositions via alternating layers of convolutional sparse coding and max pooling. When trained on natural images, the layers of our model capture image information in a variety of forms: low-level edges, mid-level edge junctions, high-level object parts and complete objects. To build our model we rely on a novel inference scheme that ensures each layer reconstructs the input, rather than just the output of the layer directly beneath, as is common with existing hierarchical approaches. This makes it possible to learn multiple layers of representation and we show models with 4 layers, trained on images from the Caltech-101 and 256 datasets. When combined with a standard classifier, features extracted from these models outperform SIFT, as well as representations from other feature learning methods.

## Overview
* "... we propose a way of learning image representations that capture structure at all scales, from low-level edges to high level object parts, in an unsupervised manner."
* Add switches to keep track of pooling selection, allowing layers to be trained based on the image itself, not just the previous layer.
* Used as a method of unsupervised training, similar to an autoencoder.

## Notes
### 1.1 Related Work
* Predictive Sparse Decomposition (DSD) ([Jarrett2009](Jarrett2009))
* Compare to Chen2010, Kavukcuoglu2010, and Zeiler2010
  * Don't impose sparse connectivity between feature maps of different layers, permitting more complexity in learned representations.
  * pooling layers
  * efficient inference schemes that scale
### 2. Approach
* Deconvolution layers try to reconstruct original image based on output of a given layer.
* Cost function tries to minimize difference between original and reconstruction, as well as l1 norm of 2D feature maps. Relative weighting is controlled by hyperparameter lambda.
* Unpooling requires the recording of switches that indicate which pixel in a feature map was selected during the pooling stage.
* Reconstruction depends only on selected feature map activation (not previous layers). However, it does depend on the switches set by the specific image. So, to see which units in an image activate a certain layer, first the switches must be recorded, and then the reconstruction done based on (maximal?) activation.
* **NO NONLINEARITY?????**
  * Allows gradients to be easily computed even with many layers (this is easy now, right?)
  * makes inference learning straightforward (this is also easy, right??)
### 2.1 Inference
* "For a given layer _l_, inference involves finding the feature maps _zl_ that minimized _Cl(y)_, given an input image _y_ and filters _f_."
* So, we are not training the filters in this step. We are finding the activation of a feature map that reconstructs the input image the closest with regards to distance in image space.
* This is an iterative method comprised of several repeated steps:
  * Gradient step (gl = RlT(Rl*zl-y)) and zl=zl-\lambdal*\betal*gl
  * Shrinkage step - create dead zone around 0 (shrink small elements of zl) to create sparsity.
  * Pooling/Unpooling - pool zl, update switches, and then unpool back to zl. After convergence, switches are fixed to train the layer above. So, a goal of inference is to determine the optimal switch settings in the current layer.
  * Perform 10 ISTA iterations per image for each layer.
### 2.2 Learning
* Learn filters, _f_, which are shared across all images.
* Learning is doing using linear conjugate gradients (CG)?
* Perform 1 ISTA on zl and 2 CG on fl for 10 epochs. This is all done after the initial 10 ISTA iterations are performed on zl?
* How does z mean anything in the inference step if f hasn't been trained yet?? -MAK
### 3. Application to object recognition
* Combine with classifier, using the Spatial Pyramid Matching (SPM) of [Lazebnik2006](Lazebnik2006).
* Process:
  * insert photo, _y_
  * take the set of M largest absolute activates from teh top layer feature maps and project each one separately down into the input to create yhat1-yhatM.
  * reconstruct 1st layer feature maps zhat1-zhatM, because they "are roughly equivalent to unnormalized SIFT features", which are the standard input to a SPM.
  * Compute separate pyramids for each zhati and average all of them to give a single pyramid for each image.
  * Pyramids from actual first layer features, z1-zM (not reconstructed ones) can also be used to improve performance.
### 4. Experiments
* Trained on 3060 images from Caltech-101 data set (30 images per class)
* Preprocessing
  * gray-scale, resized to 150x150 (zero padding to preserve aspect ratio), 13x13 Gaussian filter with \sigma=5.
* Model architecture in table 1.
* Note: by the 4th layer, the receptive field of each element (pixel) of z covers the entire image.
### 4.1 Model visualization
* 1st layer - Gabors of varying frequencies and some DC filters.
* 2nd layer - Edge junctions and curves
* 3rd layer - complex compostions
* 4th layer - fairly complete reconstructions
### 4.5 Classification and reconstruction relationship
* Sparsity is induced with lower lambda (makes the norm of z smaller).
* This is better for reconstruction than classification.
* I assume this is because higher frequency information must be contained in each feature map with small number of layers and feature maps. -MAK
### 4.6 Analysis of switch settings
* Unpooling is important for classification. They way they do it is the best of the ways they tried.

## Important references
* Comparison of image representations (SIFT and HOG?) [Winder2009](Winder2009)
* 1st paper on DeconvNets [Zeiler2010](Zeiler2010)