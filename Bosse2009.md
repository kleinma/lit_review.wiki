# Keypoint design and evaluation for place recognition in 2D lidar maps
## Michael Bosse, Robert Zlot
### Robotics and Autonomous Systems, 2009 57(12)
[link to paper](http://www.sciencedirect.com/science/article/pii/S0921889009000992)

## Abstract
We address the place recognition problem, which we define as the problem of establishing whether an observed location has been previously seen, and if so, determining the transformation aligning the current observations to an existing map. In the contexts of robot navigation and mapping, place recognition amounts to globally localizing a robot or map segment without being given any prior estimate. An efficient method of solving this problem involves first selecting a set of keypoints in the scene which store an encoding of their local region, and then utilizing a sublinear-time search into a database of keypoints previously generated from the global map to identify places with common features. We present an algorithm to embed arbitrary keypoint descriptors in a reduced-dimension metric space, in order to frame the problem as an efficient nearest neighbor search. Given that there are a multitude of possibilities for keypoint design, we propose a general methodology for comparing keypoint location selection heuristics and descriptor models that describe the region around the keypoint. With respect to selecting keypoint locations, we introduce a metric that encodes how likely it is that the keypoint will be found in the presence of noise and occlusions during mapping passes. Metrics for keypoint descriptors are used to assess the distinguishability between the distributions of matches and non-matches and the probability the correct match will be found in an approximate k-nearest neighbors search. Verification of the test outcomes is done by comparing the various keypoint designs on a kilometers-scale place recognition problem. We apply our design evaluation methodology to three keypoint selection heuristics and six keypoint descriptor models. A full place recognition system is presented, including a series of match verification algorithms which effectively filter out false positives. Results from city-scale and long-term mapping problems illustrate our approach for both offline and online SLAM, map merging, and global localization and demonstrate that our algorithm is able to produce accurate maps over trajectories of hundreds of kilometers.

## Overview
* Present an algorithm to embed arbitrary keypoint descriptors in a reduced-dimension metric space, in order to frame the problem as an efficient nearest neighbor search.
* Propose a general methodology for comparing keypoint location selection heuristics and descriptor models that describe the region around the keypoint.
* Introduce a metric that encodes how likely it is that the keypoint will be found in the presence of noise and occlusions during mapping passes.

## Notes
* Clustering keypoints descriptors into a vocabulary set was found to be not effective for reducing the effect of commonly occurring keypoints. Thus, their system must be robust to false positive matches of non-salient keypoints.
* Dataset found on the [RADISH website](http://radish.sourceforge.net/).
* [Atlas framework](Bosse2004) taken as groundtruth. Used to match keypoints for testing and validation of tuning and evaluating keypoint algorithms.
* Keypoint extraction methods
  1. Segment centroids: Intrascan - consecutive points that have small Euclidean distance become a segment. Interscan - merges close segments by mapping on a grid.
  2. Curvature clusters - Curvature = 2nd derivative of range divided by the range. Use large positive curvature (large negative curvature often results from occlusion). Location variance is usually high due to noisiness of 2nd derivative.
  3. Mean-shift convergences - Iterative method. Favors compact regions with high point densities.
  4. Keypoint orientation - Inspired by [SIFT](Lowe2004). Compute weighted histogram of all laser poin orientations in the vicinity of a potential location and then fit parabolas to peaks in the histogram. If more than one significant peak exists, duplicate keypoint to accommodate each dominant orientation.
* Evaluating keypoint extraction heuristics - evaluation metric is "stability", defined as the probability of finding a matching keypoint in the same location in two overlapping submaps. (Similar keypoint description is not necessary in this step.) Curvature is best.
* Keypoint description - must maximize signal to noise ratio. 9m empirically determined radius for descriptors.
  1. Normal orientation histogram grid - Find out what a "scan point normal" is. (98 dimensions)
  2. Orientation and projection histograms - (111 dimensions) [Bosse2008](Bosse2008) and [Weiss1994](Weiss1994)
  3. Hough transform peaks - Apply Hough transform in region around keypoint. Hough space can be viewed as 2D histogram of line parameters. Good for linear features, but not points or blobs. (176 dimensions) [Tomono2004](Tomono2004)
  4. Gestalt - Encode log-polar scan intervals around the keypoint location. Series of concentric split annuli form bins that contain the sample mean and variance of the angle to the points in that bin. (100 dimensions) [Waltheim2004](Waltheim2004)
  5. Shape context - Dartboard histogram. (96 dimensions) [Belongie2002](Belongie2002)
  6. Moment grid - Essentially fits an ellipse to the laser points within each cell. (104 dimensions)
* Descriptor normalization and dimension reduction
  * Each descriptor mapped by a nonlinear normalization function. (Use CFD to trasnform Xd to U(0,1).)
  * Resulting vectors are linearly transformed to maximize the separability between matching and non-matching descriptor pairs, using Likelihood ratio test (LRT). (LRT is the hypothesis test with the most power given a maximum acceptable false alarm rate ([Neyman-Pearson Lemma](Neyman1933)).) [Matthews correlation coefficient](Matthews1975) (MCC) is used as a measure to score the classification ability at a given threshold, allowing us to optimize the threshold. In this way, descriptors can be compared.
  * Dimensions reduced to remove elements with low signal-to-noise ratio. (This improves separability and nearest neighbor search efficiency.) **Understand this section better!**
* MCC and rank distribution used to compare keypoint descriptor models
  * **rank distribution** gauges the probability of finding a matching descriptor in the set of k-nearest neighbors as a function of k.
  * Moment grid and shape context descriptors performed best.
* Nearest neighbor search
  * Tens of thousands to millions of keypoints - database must be scalable in terms of computation and memory.
  * Must rate accuracy of **approximate kNN algorithm** based on the rate of *salient* keypoint detection as well as the probability of recovering a correct submap match based on the vote scores. Place recognition is usually performed with only a few *salient* keypoints, while many *non-salient* keypoints tend to match at random.
  * *salient* keypoints are those that are detectable on multiple passes and have similar appearance in descriptor space.
  * [Previous comparison](Zlot2009) of approximate kNN search algorithms ([kd-trees](Arya1998), [spill-trees](Liu2004a), and [locality sensitive hatching](Andoni2006))
  * Best was kd-trees using the [ANN library](http://www.cs.umd.edu/~mount/ANN).
  * [Bkd-tree](Procopiuc2003) extension was used for the online case, enabling points to be efficiently added to the database dynamically.
  * epsilon = 10 -> >90% recall rate for submap matches, despite salient keypoint recall rate of just above 30%.
* Match verification performed by increasingly complex steps.
  * Rigidity testing - Find rigid transformations using RANSAC or by finding a cluster "... by selecting the transformation with the highest number of other transformations that differ by less than a predetermined threshold." ????
  * Histogram correlation-based map matching ([Weiss1994](Weiss1994) and [Bosse2008](Bosse2008)) - Orientation histograms (helped by entropy sequences) plus two weighted projection histograms per orientation histogram.
  * Iterative scan matching - Correspondence: Varient of ICP which includes surface normals called "[Iterative Closest Surface](Bosse2008)" (ICS). Optimization: Robust outlier weighting assumes a Cauchy error distribution (instead of Gaussian) smoothly down-weights non-overlapping parts of map, moving objects, and ground strikes. Less likely to get stuck in local minima. ICS seeded with results from previous step.
  * Pose graph optimization - compute global pose for each submap using relative coordinate transformations between submaps as constraints. Edges in pose graph are formed from loop closure detection and from sequential genesis of submaps. Ignore translations and solve for rotations. Then assume previous rotations and solve for translations. "Outlier transformations are discovered and discarded by iteratively reweighting each constraint by a Cauchy influence funtion of its residual in an M-estimator framework."
* Tested on cars in suburbs and in an industrial environment with 27 relocalization events.


## Important references
