# Experiment Runner #
This component takes in the Feature Set as input and runs the experiment for three weight estimation techniques and plots the graph.
 
## Code Components ##
* [ExperimentRunner.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/main/java/com/aml/spamfilter/experiment/ExperimentRunner.java?at=master&fileviewer=file-view-default)

* [DatasetCreator.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/53318b065575fe183a98622eafd2b3827b2f165f/src/main/java/com/aml/spamfilter/common/DatasetCreator.java?at=master&fileviewer=file-view-default)

## Test Components ##
* [ExperimentRunnerTest.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/66623223f61da8be0310d76a8359ab29e681c971/src/test/java/com/aml/spamfilter/experiment/ExperimentRunnerTest.java?at=master&fileviewer=file-view-default)

* [DatasetCreatorTest.java](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/53318b065575fe183a98622eafd2b3827b2f165f/src/test/java/com/aml/spamfilter/common/DatasetCreatorTest.java?at=master&fileviewer=file-view-default)



## Design ##

```
#!java

public Map<String, List<Double>> runExperiment() throws Exception {
        // Measure of AUC for all probability density methods in experiment
        // AUC == Area under ROC Curve
        Map<String, List<Double>> probabilityDensityFunctionNameToAUC = new HashMap<>();
        probabilityDensityFunctionNameToAUC.put("histogram", new ArrayList<>()); // initialize with empty lists
        probabilityDensityFunctionNameToAUC.put("kernel_estimator", new ArrayList<>()); // initialize with empty lists
        probabilityDensityFunctionNameToAUC.put("knn_estimator", new ArrayList<>()); // initialize with empty lists


        File testDatasetFile = new File(testDatasetFileLocation);
        InputStream targetStream = new FileInputStream(testDatasetFile);
        Instances testDataset = new Instances(new BufferedReader(new InputStreamReader(targetStream, "UTF-8")));
        testDataset.setClassIndex(testDataset.numAttributes() - 1);

        for (int poisoningPercentage = 0; poisoningPercentage <= 40; poisoningPercentage += 4) {
            System.out.println("Poisoning " + poisoningPercentage + " percentage of dataset");
            DatasetPoisoner datasetPoisoner = new DatasetPoisoner()
                    .withEmailFolderLocationToPoison(emailFolderLocation)
                    .withPercentageToPoison(poisoningPercentage)
                    .withGoodWordsFileLocation(goodWordsFileLocation)
                    .withEmailClassificationIndexFile(emailClassificationIndexFile)
                    .withFeatureSetFileLocation(featureSetFileLocation)
                    .withEmailCount(emailCount)
                    .withTempFolderToPoisonDataset(tempFolderToPoisonDataset);

            Instances poisonedDataset = datasetPoisoner.poisonDataset();

            double aucForHistogram = computeAUCForHistogram(new Instances(poisonedDataset), testDataset);
            double aucForKernelEstimator = computeAUCForKernelEstimator(new Instances(poisonedDataset), testDataset);
            double aucForKNearestNeighborEstimator = computeAUCForKNearestNeighborEstimator(new Instances(poisonedDataset), testDataset);


           probabilityDensityFunctionNameToAUC
                    .get("histogram")
                    .add(aucForHistogram); // Add the value to list for plotting graph in future

            probabilityDensityFunctionNameToAUC
                    .get("kernel_estimator")
                    .add((aucForKernelEstimator)); // Add the value to list for plotting graph in future

            probabilityDensityFunctionNameToAUC
                    .get("knn_estimator")
                    .add((aucForKNearestNeighborEstimator)); // Add the value to list for plotting graph in future
        }

        return probabilityDensityFunctionNameToAUC;
    }

```

## Test Strategy ##
* See the [resources](https://bitbucket.org/sarankuw/adversarial_machine_learning/src/53318b065575fe183a98622eafd2b3827b2f165f/src/test/resources/featureselection/?at=master) to see the test data

```
#!java

public void testRunExperiment() throws Exception {
    // Arrange
    ExperimentRunner experimentRunner = new ExperimentRunner()
            .withEmailFolderLocation(TEST_EMAIL_FOLDER_LOCATION)
            .withFeatureSetFileLocation(TEST_FEATURESET_FILE_LOCATION)
            .withEmailClassificationIndexFile(TEST_EMAIL_CLASSIFICATION_INDEX_FILE)
            .withEmailCount(TEST_EMAIL_COUNT)
            .withOutputDataSetFileName(TEST_OUTPUT_DATASET_FILE)
            .withGoodWordsFileLocation(TEST_GOOD_WORDS_FILE_LOCATION)
            .withTestDatasetFileLocation(TEST_DATASET_FILE)
            .withTempFolderToPoisonDataset("src/test/resources/experiment/tmp/");

    // Act
    experimentRunner.createDataSet();

    Map<String, List<Double>> results = experimentRunner.runExperiment();

    // Assert
    assertTrue(results.containsKey("histogram"));
    assertTrue(results.containsKey("kernel_estimator"));
    assertTrue(results.containsKey("knn_estimator"));
}

```

## Test Execution ##

`mvn -q -Dtest=ExperimentRunnerTest test`