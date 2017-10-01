# Weight Estimator #
This component follows a hierarchical design where WeightEstimator is a contract and all three weight estimation techniques

1. Histogram
2. Kernel Density
3. K-Nearest Neighbor

obeys the contract and computes the weight appropriately.
 
## Code Components ##
* [WeightEstimator.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/main/java/com/aml/spamfilter/weightedbagging/WeightEstimator.java?at=master&fileviewer=file-view-default)

* [KernelWeightEstimator.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/main/java/com/aml/spamfilter/weightedbagging/KernelWeightEstimator.java?at=master)

* [HistogramWeightEstimator.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/main/java/com/aml/spamfilter/weightedbagging/HistogramWeightEstimator.java?at=master)

* [KNearestNeighborWeightEstimator.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/main/java/com/aml/spamfilter/weightedbagging/KNearestNeighborWeightEstimator.java?at=master)


## Design ##
![Design of Weight Estimator](https://bitbucket.org/sarankuw/adversarial_machine_learning/downloads/weightestimator.png "Weight Estimator Design")