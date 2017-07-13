# Visualizing higher-layer features of a deep network
## Dumitru Erhan, Yoshua Bengio, Aaron Courville, and Pascal Vincent
### Technical Report 1341, D´ epartement d’Informatique et Recherche Op´ erationnelle, 2009-06-09
[link to paper](http://igva2012.wikispaces.asu.edu/file/view/Erhan+2009+Visualizing+higher+layer+features+of+a+deep+network.pdf)

## Abstract
Deep architectures have demonstrated state-of-the-art results in a variety of settings, especially with vision datasets. Beyond the model definitions and the quantitative analyses, there is a need for qualitative comparisons of the solutions learned by various deep architectures. The goal of this paper is to find good qualitative interpretations of high level features represented by such models. To this end, we contrast and compare several techniques applied on Stacked Denoising Autoencoders and Deep Belief Networks, trained on several vision datasets. We show that, perhaps counter-intuitively, such interpretation is possible at the unit level, that it is simple to accomplish and that the results are consistent across various techniques. We hope that such techniques will allow researchers in deep architectures to understand more of how and why deep architectures work

## Overview
* Demonstrate good qualitative interpretations of high level features represented in Stacked Donoising Auto-encoders and Deep Belief Networks.

## Notes
### 1. Introduction
* Densely connected network.
* There was a problem with initializing deep, densely connected networks. [Hinton2006](Hinton2006) initialized them with unsupervised models such as Restricted Boltzmann Machines (RBMs).
* Others did similar things with auto-associators and related models ([Bengio2007](Bengio2007) and [Ranzato2007](Ranzato2007)). Review in [Bengio2009](Bengio2009)
* Explore generative abilities of DBM to gain insight into individual hidden units.
### 2. The Models
* First model is a Deep Belief Network (DBN) ([Bengio2007](Bengio2007) and [Hinton2006](Hinton2006))
* Second model is a Stacked Denoising Auto-Encoder (SDAE) ([Vincent2008](Vincent2008))
* Good description of SDAEs and some references.
### 3. Maximizing the activation


## Important references
