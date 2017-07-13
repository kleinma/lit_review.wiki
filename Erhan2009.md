# Visualizing higher-layer features of a deep network
## Dumitru Erhan, Yoshua Bengio, Aaron Courville, and Pascal Vincent
### Technical Report 1341, D´ epartement d’Informatique et Recherche Op´ erationnelle, 2009-06-09
[link to paper](http://igva2012.wikispaces.asu.edu/file/view/Erhan+2009+Visualizing+higher+layer+features+of+a+deep+network.pdf)

## Abstract
Deep architectures have demonstrated state-of-the-art results in a variety of settings, especially with vision datasets. Beyond the model definitions and the quantitative analyses, there is a need for qualitative comparisons of the solutions learned by various deep architectures. The goal of this paper is to find good qualitative interpretations of high level features represented by such models. To this end, we contrast and compare several techniques applied on Stacked Denoising Autoencoders and Deep Belief Networks, trained on several vision datasets. We show that, perhaps counter-intuitively, such interpretation is possible at the unit level, that it is simple to accomplish and that the results are consistent across various techniques. We hope that such techniques will allow researchers in deep architectures to understand more of how and why deep architectures work

## Overview
* Demonstrate good qualitative interpretations of high level features represented in Stacked Donoising Auto-encoders and Deep Belief Networks.
* Compares this method to sampling from a unit and linear combinations of lower layer filters, which are two previously described techniques.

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
* We can maximize the activation by performing gradient descent on the input space!
* Non-convex, so thought needs to be done to choose minimum or minima.
* Hyperparameters such as learning rate and stopping criterion must be chosen.
### 4. Sampling from a unit of a Deep Belief Network
* (Statistics that is kind of hard to follow.)
* I think it is saying that we would get the same distribution by sampling over all the possible inputs to the unit as we would with gradient descent.
### 5. Linear combination of previous layers' filters
* [Lee2008](Lee2008) and [Lee2009](Lee2009) look at the 2nd and 3rd layers respectively by taking a weighted linear combination of the previous layer's filters (without nonlinearities). Only the highest weighted filters to each unit are chosen (and this is a limitation of the method).
* There is a connection between the gradient descent method and that of [Lee2008](Lee2008), which is shown here.
### 6.1 Experiments - Data and Setup
* Extended MNIST [Loosli2007](Loosli2007) with stochastic elastic deformations (2.5 million 28x28).
* Whitened natural image patches [Olshausen1996](Olshausen1996) (100,000 12x12).
### 6.2 Experiments - Activation Maximization
* Initialization of gradient descent had little effect on final outcome.
* Sensitivity analysis shows that units are sensitive to their own max activation image and not to others.
* 1st layer of SDAE for natrual images don't look great, way worse then the DBN. However, the 2nd and 3rd layer looks just as good.
### 6.3 Experiments - Sampling a unit
* Sampling produces "examples" from the underlying distribution, as opposed to features.
### 6.4 Experiments - Comparison of methods
* Activation maximization is the best. Linear combo only finds parts of features and sampling produces examples from the distribution.
### 6.5 Experiments - Limitations
* Breaks down at 20x20 pixel images.
* Predicts the ability to do this in CNNs! :)

## Important references
* Review of Deep Belief Networks (DBN) [Bengio2007](Bengio2007) and [Hinton2006](Hinton2006)
* Stacked Denoising Auto-Encoder (SDAE) [Vincent2008](Vincent2008)