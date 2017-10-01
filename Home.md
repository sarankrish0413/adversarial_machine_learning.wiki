# Welcome

I have utilized this wiki to document technical in-depth details of every part of this research project in detail. The sections in the wiki are ordered in way to read and understand the work done as a story.

## Introduction
The intention of this research project is to perform a comparative study of few non-parametric methods of estimating probability density function, namely,

1. Histogram
1. Kernel Density Estimation 
1. K-Nearest Neighbor

and use each of these methods with weighted bagging for re-sampling with lower probability weights.

I have took the [TREC 2007](http://plg.uwaterloo.ca/~gvcormac/treccorpus07/) dataset which contains around 75K emails and perform weighted bagging to classify them as spam or ham. I have setup the poisoning attack very similar to the approach mentioned [1] (i.e.) for every poisoning percentage from 0% to 20% stepping 2% each time I poison the dataset and classify using weighted bagging and keep track of [AUC](https://weka.wikispaces.com/Area+under+the+curve) of weighted bagging classifier. I will do this procedure for the above mentioned weight estimation techniques and compare performance.  

## Technical Components
There are three components whose functionality goes by its name. Please read the detailed design of each component by following the link.

* [Feature Set Creation](https://github.com/sarankrish0413/adversarial_machine_learning/wiki/Feature-Set-Creation)
* [Experiment Runner](https://github.com/sarankrish0413/adversarial_machine_learning/wiki/Experiment-Runner)
* [Weight Estimator](https://github.com/sarankrish0413/adversarial_machine_learning/wiki/Weight-Estimator)

## References
[1] Battista Biggio, Igino Corona, Giorgio Fumera, Giorgio Giacinto, and Fabio Roli. Bagging classifiers for fighting poisoning attacks in adversarial classification tasks. In International Workshop on Multiple Classifier Systems, pages 350–359. Springer, 2011.