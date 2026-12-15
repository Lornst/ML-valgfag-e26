# DNN Simulator exercise (Classification) (James McCaffrey)

> Konverteret fra Google Docs. Billeder (data-tabeller) er ikke med. Se [originalen](https://docs.google.com/document/d/11tZXr-dXhXkSlXiX2LfWWFIvqmBsH2uFhkaZIOCXYOQ/edit).

**Start here.** We use the same tool as in the previous exercise ([DNN-simulator](https://dnn.jakup.dk/)).

If you haven't seen it yet: [DNN Simulator Basic, 7 min](https://screenpal.com/watch/cZnhlxVdII5)

## Video
Watch the first 35 min of the McCaffrey video (link in the original). It will help you understand the problem.

## Data
- **Training data:** the first five rows of the data image. Use them to train the model.
- **Test data:** the last row. Use it to make a prediction after the model has been trained.

## Data preparation and encoding
Convert the raw data to numbers between -1.0 and 1.0.

- The Sex category has been changed to -1.0 and 1.0 for Male and Female respectively.
- The Religion category has been split into three subcategories (Pres, Cath, Other).
- The whole dataset is now more similar in range.

*(Note: Age and Income have been changed from 3.8 and 5.1 respectively, compared with the McCaffrey video.)*

## Exercise 1
Insert the training data from the previous step. Also insert values for a net that corresponds to the training data.

## Exercise 2: make predictions
Test whether the model works. You can click a neuron in the simulator and insert data. Do this for all the input neurons (except the bias).

When everything is inserted, press **Forward Propagation**. The model's prediction appears on the far right of your outputs.

The input data to predict is (Age, Income, Sex, Religion).

**Question:** does your solution also give "Dem" as the answer?
