# Adaptive Deconvolutional Networks for Mid and High Level Feature Learning
## Matthew D. Zeiler, GrahamW. Taylor and Rob Fergus
### Computer Vision (ICCV), 2011 IEEE International Conference on, 2011, Barcelona, Spain
[link to paper](http://ieeexplore.ieee.org/abstract/document/6126474/)

## Abstract
We present a hierarchical model that learns image decompositions via alternating layers of convolutional sparse coding and max pooling. When trained on natural images, the layers of our model capture image information in a variety of forms: low-level edges, mid-level edge junctions, high-level object parts and complete objects. To build our model we rely on a novel inference scheme that ensures each layer reconstructs the input, rather than just the output of the layer directly beneath, as is common with existing hierarchical approaches. This makes it possible to learn multiple layers of representation and we show models with 4 layers, trained on images from the Caltech-101 and 256 datasets. When combined with a standard classifier, features extracted from these models outperform SIFT, as well as representations from other feature learning methods.

## Overview
* "... we propose a way of learning image representations that capture structure at all scales, from low-level edges to high level object parts, in an unsupervised manner."
* Add switches to keep track of pooling selection, allowing layers to be trained based on the image itself, not just the previous layer.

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

## Important references
* Comparison of image representations (SIFT and HOG?) [Winder2009](Winder2009)