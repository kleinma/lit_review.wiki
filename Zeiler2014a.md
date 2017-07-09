# Visualizing and Understanding Convolutional Networks
## Matthew D. Zeiler and Rob Fergus 
### European Conference on Computer Vision, 2014
[link to paper](http://link.springer.com/chapter/10.1007/978-3-319-10590-1_53) and [arXiv](https://arxiv.org/abs/1311.2901)

## Abstract
Large Convolutional Network models have recently demon- strated impressive classification performance on the ImageNet bench- mark Krizhevsky et al. [18]. However there is no clear understanding of why they perform so well, or how they might be improved. In this paper we explore both issues.We introduce a novel visualization technique that gives insight into the function of intermediate feature layers and the oper- ation of the classifier. Used in a diagnostic role, these visualizations allow us to find model architectures that outperform Krizhevsky et al. on the ImageNet classification benchmark. We also perform an ablation study to discover the performance contribution from different model layers.We show our ImageNet model generalizes well to other datasets: when the softmax classifier is retrained, it convincingly beats the current state-of- the-art results on Caltech-101 and Caltech-256 datasets.

## Overview
* "... introduce a visualization technique that reveals the input stimuli that excite individual feature maps at any layer in the model."
* "... perform a sensitivity analysis of the classifier output by occluding portions of the input image, revealing which parts of the scene are important for classification."

## Notes
* Network
  * Convolution layers
  * rectified linear activation function
  * [optionally] max pooling
  * [optionally] "... a local contrast operation that normalizes the responses across feature maps." ???
  * a few fully connected layers at the top
  * a softmax classifier
* A *deconvnet* is attached to each layer.
* Unpooling (with switching), Rectification, and filtering
  * "... the deconvnet uses transposed versions of the same filters, but applied to the ... output of the previous layer." (Is this like an autoencoder? -MAK)
* Network similar to [AlexNet](Krizhevsky2012) except not split across two GPUs.
* Features visualized with nine image sections that maximized the feature the most.
* Features tend to be invariant to translation and scaling, but not rotation. More invariance in upper layers than in lower layers.
* Lowering kernel size and stride length brings out more mid-frequency information in layer one and removes aliasing in layer two. This also improves classification performance. Visualization was crucial to determining these architecture changes.
* Occlusion experiments: Strongest features may not be the most important to the classifier. E.g. The human face and the letters activate the strongest feature maps. However, the dog's head and the wheel are most important for correct classification. This means that dog and wheel classes weight other feature maps highly for classification.
* Masking eyes and noses on dog faces have a larger effect on layer 5 than masking random areas of the image. There is some effect on layer 7 but not as strong. This is possibly due to the fact that layer 7 takes more into account than just eyes and noses, i.e. a more complex feature.
* Increasing layer size can offer improvements to a degree but then results in over-fitting. (No batch-norm used.)
* Increasing number of layers (tried up to 7) helped in classification.
* Features "... show many intuitively desirable properties such as compositionality, increasing invariance[,] and class discrimination as we ascend the layers."
* Pre-trained networks can result in good classification for small training sets.

## Important references
[Zeiler, M. D., Taylor, G. W., & Fergus, R. (2011). Adaptive Deconvolutional Networks for Mid and High Level Feature Learning. In Computer Vision (ICCV), 2011 IEEE International Conference on (pp. 2018–2025). Barcelona, Spain: IEEE. https://doi.org/10.1109/ICCV.2011.6126474](Zeiler2011)