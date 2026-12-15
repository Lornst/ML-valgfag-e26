# Python Keras exercise (Classification) (James McCaffrey)

> Konverteret fra Google Docs. Billeder er ikke med. Se [originalen](https://docs.google.com/document/d/1slBsqh6FAm2qxcQ-dB3sWr6ovz0Q1AjkumJyNrxN-8w/edit).

## Video
Get started with Machine Learning in Python.

See the video "From DNN Simulator til Keras". It uses a slightly different simulator, but it behaves exactly like dnn.dataprog.dk.

If you haven't already seen it, watch the first 35 min of the McCaffrey video. It will help you understand the problem.

## Data
Same data as in the [simulator exercise](opgave-2-simulator-mccaffrey.md).

- Use only the first 5 rows for training.
- Use the last row for testing.

## Exercise 1: data preparation
Convert the raw data to numbers between -1.0 and 1.0.

- The Sex category has been changed to -1.0 and 1.0 for Male and Female respectively.
- The Religion category has been split into three subcategories (Dem, Rep, Ind).
- The whole dataset is now more similar in range.

Save your prepared data in a NumPy array, as shown in the "AND gate" video.

Now you are ready for Exercise 2.

## Exercise 2
**Make a Keras model** and train it with the data from the NumPy array above.

**Make predictions:** when training is done, see if your model can predict "Democrats", like the image in the original.

## Hand-in
A screenshot of your Google Colab solution where the following are visible:
- code
- data preparation
- training
- prediction
