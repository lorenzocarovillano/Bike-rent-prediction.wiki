## Project Definition: Bike rent prediction

![dataset-cover](https://user-images.githubusercontent.com/108892135/226370618-2aedf36c-29c5-4522-a70d-47d15407e8ac.jpg)

## Project scheme

Here we describe how the project should be developed, or better what are the expected inputs and outputs.
Each student should deliver a project that corresponds to the project scheme.
We are inspired by [Kaggle Competitions](https://www.kaggle.com/competitions), so we will use the same format.

### Inputs

Data are provided in the `DataProject` folder.
The idea is to use such data to solve a problem.

We will use the following data structures:

- **DataProject**: a directory containing one or more csv files.
  - `train.csv`: training data with labels.
  - `test.csv`: test data with no labels.
  - `sample_submission.csv`: sample submission.
  - `VariableDefinitions.csv`: a csv file containing a description of the data.

### Outputs

These are the expected outputs of the project.

- **Bike rent prediction Submission.csv**: a csv file containing the results of the project, according to the sample submission format.
- **Bike rent prediction.ipynb**: a notebook file containing analysis, relevant choices and results comments and explanations.
- **Bike rent prediction model.joblib**: a file containing the trained model in the form of a pipeline.