## 1. Select which type of test you want to conduct.

****You can choose one from the following tests:****

* Chi-Test
* Sample vs Sample
* Sample vs Population

## 2. Upload your dataset.

This dataset will be the entire dataset that you have and ****will be used as the population****, and its file type should be ****.csv****. 
The sample groups will be taken from this population dataset.

## 3. Input the requirements based on the test you selected

### Chi-Test

****Requirements:****
1. The feature and its values to get sample group A by 
2. The feature and its values to get sample group B by

****Steps:****
a. Under the Generate Samples section, type in the feature code (refer to your Initial Variable Descriptor/InitialVarDesc.csv).
b. Click the 'Show Features' button.
c. If the feature code exists, a list of all of the values of that feature will be displayed.
d. Select the value/s. Your sample group A will consist of the data that have those selected values in the feature.
e. Repeat steps a to d but for sample group B.

### Sample vs Sample

****Requirements:****
1. The feature and its values to get sample group A by
2. The feature and its values to get sample group B by
3. Feature and its values to compare the two sample groups by

****Steps:****
a. Under the Generate Samples section, type in the feature code (refer to your Initial Variable Descriptor/InitialVarDesc.csv).
b. Click the 'Show Features' button.
c. If the feature code exists, a list of all of the values of that feature will be displayed.
d. Select the value/s. Your sample group A will consist of the data that have those selected values in the feature.
e. Repeat steps a to d but for sample group B.
f. Under the Z-Test section, type in the feature code you want to compare the samples by.
g. Under the Z-Test section, click the 'Enter Feature Code' button.
h. If the feature code exists, a list of all of the values of that feature will be displayed.
i. Select the values you want to compare the samples by.

### Sample vs Population

****Requirements:****
1. The feature to get all of the samples by
2. The confidence interval
3. Feature and its values to compare each sample to the population by

****Steps:****
a. Under the Generate Samples section, type in the sample feature code (refer to your Initial Variable Descriptor/InitialVarDesc.csv).
b. Click the 'Enter Sample Feature' button.
c. If the sample feature code exists, that and its description will be set and displayed.
d. Under the Z-Test section, select your confidence interval value.
g. Under the Z-Test section, click the 'Enter Feature Code' button.
h. If the feature code exists, a list of all of the values of that feature will be displayed.
i. Select the values you want to compare the samples by.


## 4. Start testing
You can either:
a. Immediately test what you inputted by clicking the 'Test' button, or you can queue it if you want to conduct multiple tests.
b. Queue it if you want to conduct multiple tests by clicking the 'Enqueue' button. Click on the 'Test Queue' button once you want to test the queue.

You will be prompted when the test/s are complete and what the results files are called. 


