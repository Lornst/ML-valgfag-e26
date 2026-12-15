# Jon's Deep Neural Network Guide

> Konverteret fra Google Docs. Billeder er ikke med. Original: [Google Docs](https://docs.google.com/document/d/1FNqbPIte9t2wwo3CRLtQHv8Gx9ihQNZ3VEHbY7YBWWs/edit)

This is a guide on how to implement different deep neural networks in Python. Each step shows the concept and the Python code (comments in the original are orange).

You have to:
- replace values such as the GitHub repo, folder name and file name
- decide which columns in the DataFrame are relevant for the input (X)
- decide which column(s) in the DataFrame are relevant for the output (y)
- decide what type of machine learning is relevant
- decide the number of output neurons
- decide the number of hidden layers
- choose a loss function
- choose a learning rate
- choose the number of epochs
- train the model
- evaluate the model's prediction on unseen data

**Menu:** [DNN](#deep-neural-network-dnn-supervised-learning) · [CNN](#convolutional-neural-network-cnn) · [RNN](#recurrent-neural-networks-rnn) · [SOM](#self-organizing-map-som-unsupervised-learning) · [Reinforcement Learning](#reinforcement-learning) · [Keras to webserver guide](keras-til-webserver.md) · [Hardware](#hardware)

---

## Deep Neural Network (DNN) Supervised Learning

### 1. General tips
Use `print(someVariable)` to check that you get the correct value after each step.
```python
print(dataframe.iloc[0:5, :])   # first 5 rows and all columns of a Pandas dataframe
print(myArray[0:6, 0:4])        # first 6 rows and first 4 columns of a numpy 2d-array
```

### 2. Import libraries
```python
# DNN imports
import numpy as np
import pandas as pd
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from tensorflow.keras.models import Sequential, load_model
from tensorflow.keras.layers import Dense
from tensorflow.keras.optimizers import Adam
from sklearn.metrics import confusion_matrix, accuracy_score
from pickle import dump, load
```
```python
# ConvNext imports
from tensorflow.keras.layers import Input, Lambda, Dense, Flatten, Dropout, GlobalAveragePooling2D
from tensorflow.keras.callbacks import EarlyStopping, ModelCheckpoint, ReduceLROnPlateau
from tensorflow.keras.models import Model, load_model
from tensorflow.keras.applications.convnext import ConvNeXtTiny, preprocess_input
from tensorflow.keras.preprocessing import image
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.optimizers import Adam
from sklearn.metrics import confusion_matrix
import numpy as np
import matplotlib.pyplot as plt
from glob import glob
import itertools
```

### 3. Clone repository
```python
!rm -r machine-learning/  # first remove folder, if present
!git clone https://github.com/joneikholmkea/machine-learning
```

### 4. Get data
```python
dataFrame = pd.read_csv('machine-learning/myFile.csv')  # replace with your file, if you have your own
```

### 5. Look at data
```python
dataFrame.head()  # see the first 5 rows
```

### 6. Handle missing data
```python
dataFrame.isnull().sum()          # count rows with missing values per column
dataFrame.dropna(inplace=True)    # remove rows with missing values
# Thanks to David F. R. Petersen
```

### 7. Assign X and y from dataframe
```python
pd.set_option('display.max_columns', None)  # print all columns
X = dataFrame.iloc[:, 5:12]  # select relevant rows and columns for X (here all rows and columns 5..11)
y = dataFrame.iloc[:, -1]    # select column(s) for y (here all rows and only the last column)
# Capital X and lower-case y come from linear algebra. The input is often a 2D array (matrix, X),
# while the output is often a 1D array (vector, y)
```

### 8. Convert text to categorical data + convert to numpy array
```python
X = pd.get_dummies(X)          # convert ALL text columns to categorical variables (one-hot), e.g. gender, country
columnNames = list(X.columns)  # grab column names before converting to numpy array
X = X.values                   # convert from Pandas dataframe to numpy array
y = y.values
```

### 9. Scale data
```python
scaler = StandardScaler()       # will change data so mean = 0 and standard deviation = 1
X = scaler.fit_transform(X)     # calculate mean and std and transform
# only use this if the data is outside -10.0 ... 10.0 (rule of thumb)
# save the scaler for later use, e.g. in a webserver
dump(scaler, open('scaler.pkl', 'wb'))
# to load the scaler: scaler = load(open('scaler.pkl', 'rb'))
```

### 10. Split data into training and test
```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 11. Create model
```python
model = Sequential()
model.add(Dense(4, activation='relu'))  # 4 outputs; adapts automatically to the number of inputs
model.add(Dense(4, activation='relu'))
model.add(Dense(4, activation='relu'))
model.add(Dense(1, activation='sigmoid'))  # final output node; here only one output neuron
adam = Adam(learning_rate=0.001)  # you may have to change learning_rate if the model does not learn
model.compile(loss='binary_crossentropy', optimizer=adam, metrics=['accuracy'])
# loss='binary_crossentropy'      for two-class classification
# loss='categorical_crossentropy' for multi-class classification
# loss='mse' (mean squared error) for regression (e.g. the Age/Height exercise)
# metrics=['accuracy'] for classification only: successful predictions / total predictions
```

### 12. Train
```python
model.fit(X_train, y_train, epochs=100, verbose=1)  # does the actual WORK. verbose=1 shows output, 0 = none
```

### 13. Show loss vs. epochs
```python
loss = model.history.history['loss']
sns.lineplot(x=range(len(loss)), y=loss)
```

### 14. Get model prediction accuracy on test data
```python
model.evaluate(X_test, y_test, verbose=1)
```

### 15. Confusion matrix
Get details about each type of prediction.
```python
y_pred = model.predict(X_test)
y_pred = (y_pred > 0.5)  # new array with True/False based on the boolean test
cm = confusion_matrix(y_test, y_pred)
print(cm)
# returns a 2D array like this (similar numbers):
# [[1544   63]
#  [ 218  175]]
# Top-left:     1544 correct predictions of 0
# Top-right:      63 incorrect predictions of 1, when y_test was 0
# Bottom-left:   218 incorrect predictions of 0, when y_test was 1
# Bottom-right:  175 correct predictions of 1
```

### 16. Predict a single new value
```python
print(columnNames)  # print column names first, so you enter new data in the correct columns
new_value = [[34, 1, 0, 7900, 0, 0, 1, 0, 1, 0, ...]]  # 2D array, only numbers + dummy variables
# TODO, JON: tool to getDummies() for new predictions
new_value = scaler.transform(new_value)  # don't forget to scale!
model.predict(new_value)
```

### 17. Save model for later
```python
model.save('my_model.h5')  # creates an HDF5 file 'my_model.h5'
```

### 18. Load model
```python
myModel = load_model('my_model.h5')  # ready for predicting right away
```

---

## Convolutional Neural Network (CNN)
See also the [Google Sheet explanation](https://docs.google.com/spreadsheets/d/1K9Lm6oY3HFH5Au3iw9zn8fB4spsG4AQ98XdS38TXwG0/edit).

### 1. Import libraries
```python
import tensorflow as tf
import numpy as np
# removed: from keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D
from tensorflow.keras.layers import MaxPool2D
from tensorflow.keras.layers import Flatten
from tensorflow.keras.layers import Dense
from keras.preprocessing import image
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.models import load_model
from matplotlib import pyplot
```

### 2. Copy image files from GitHub to your Colab project
```python
!rm -r machine-learning/  # first remove folder, if present already
!git clone https://github.com/joneikholmkea/machine-learning
# Alternative 1: use your own GitHub account, if you have images there
# Alternative 2: download these images and upload the folder to Colab
```

### 3. Set constants
This makes it easier to adjust for future problems. The examples below use hard-coded values for clarity, though.
```python
targetSize = 28            # pixel dimension after ImageDataGenerator has processed
no_of_filters = 2          # how many different filters
color = 'grayscale'        # use 'rgb' for color images
classMode = 'categorical'  # 'categorical' for >= 2 classes, 'binary' for two-class problems with sigmoid
trainingFiles = 'machine-learning/img/digits/straightLines'  # change according to your setup
```

### 4. Image augmentation
Prepare images before training the model. Optional: also create a test generator, to make a test set in the next step.
```python
train_datagen = ImageDataGenerator(
    rescale=1./255,           # change pixel value from 0-255 to 0.0-1.0
    shear_range=0.2,          # distort the image sideways
    zoom_range=0.2,           # zoom a little
    rotation_range=20,        # rotate 20 degrees
    width_shift_range=0.2,    # change width
    height_shift_range=0.2,   # change height
    # horizontal_flip=True    # use only when relevant
)
# shear, zoom, flip etc. "disturb" the images. This makes the model more robust and reduces overfitting.

# Optional:
test_datagen = ImageDataGenerator(rescale=1./255)  # no zoom or shear, since this is test data
```

### 5. Create a training set object
This is given as argument to `model.fit(...)` later. Find out which number (0 or 1) each class belongs to. Optional: create a test set object the same way, with a different path.
```python
training_set = train_datagen.flow_from_directory(
    trainingFiles,                          # path to folder with images
    target_size=(targetSize, targetSize),   # size of output image, e.g. 28 x 28 pixels
    batch_size=32,                          # how many images to load at a time
    class_mode=classMode,                   # 'categorical' for >2 classes, 'binary' for two classes
    color_mode=color)                       # 'grayscale' for black/white, 'rgb' for color
print(training_set.class_indices)  # indices for each class, e.g. horizontal = 0, vertical = 1

# Optional:
test_set = test_datagen.flow_from_directory(
    'myFolder/path/to/test_images',
    target_size=(targetSize, targetSize),
    batch_size=32,
    class_mode=classMode,
    color_mode=color)
```

### 6. Create model
- **Convolutional layer:** runs filters across the input image and outputs a new, smaller image, where pixel values that match the filters are preserved.
- **Max pooling:** scans 4 pixels and keeps the one with the highest value, then moves 2 pixels to the right and repeats.
- **Flatten:** converts a 2D array to a 1D array.
```python
model = Sequential()
model.add(Conv2D(filters=no_of_filters,  # number of filters; higher for more complex images
                 kernel_size=3,          # size of filter, typically 3 (3x3)
                 activation="relu",      # often 'relu' on layers before the last
                 input_shape=[targetSize, targetSize, 1]))  # 28x28 pixels, 1 = channels (B/W = 1, color = 3)
model.add(MaxPool2D(pool_size=2, strides=2))  # reduce image size: 4 pixels become 1
# pool_size: size of the square converted to one pixel, often 2 (2x2)
# strides: how many pixels to move right after each pooling, often 2
# You are free to add more Conv2D and MaxPool2D layers to make the model smarter
model.add(Flatten())  # convert the output to a single column, shape (length, 1)
```

### 7. Add hidden layer(s) and output layer
Just as in [DNN step 11](#11-create-model). Call `model.compile(...)` to prepare the model for training.
```python
model.add(Dense(units=4, activation="relu"))     # here 4 neurons for a simple problem
model.add(Dense(units=1, activation="sigmoid"))  # one output neuron, sigmoid
adam = Adam(learning_rate=0.01)
model.compile(optimizer=adam, loss='categorical_crossentropy', metrics=['accuracy'])
# here parameters are set to solve a two-class problem using categorical_crossentropy
# metrics=['accuracy'] for classification (not regression)
```

### 8. Train
```python
model.fit(x=training_set, epochs=4)  # increase epochs as needed
# if you made a test_set in step 5, pass it like this: validation_data=test_set
# the model will evaluate against the test set after each epoch without training on those images
```

### 9. Optional: get model prediction accuracy on test data
```python
model.evaluate(test_set)  # predicts ALL test images and returns the accuracy
# labels are inferred automatically from the folder structure of the image files
```

### 10. Predict a single new value
Prepare the image first, then print the result.
```python
singlePred = 'machine-learning/img/digits/straightLinesPredict/horizontal.png'
test_image = image.load_img(singlePred, target_size=[targetSize, targetSize], color_mode=color)
# set the SAME parameters as during training in step 5
# possible fix: image.image_utils.load_img
test_image = image.img_to_array(test_image)        # convert image to array
test_image = np.expand_dims(test_image, axis=0)    # add an extra dimension for the batch
# axis=0 adds a new dimension so shape goes from (28, 28, 1) to (1, 28, 28, 1), as TensorFlow requires
result = model.predict(test_image / 255.0)          # remember to divide each pixel value by 255.0
print("result is: " + str(result[0][0]))
if result[0][0] < 0.5:  # depends on training_set.class_indices
    print("A")
else:
    print("vertical")
```

---

## Recurrent Neural Networks (RNN)

### 1. Import libraries
```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.preprocessing import MinMaxScaler
from numpy.core.fromnumeric import shape
from keras.models import Sequential
from keras.layers import Dense, LSTM, Dropout
from tensorflow.keras.optimizers import Adam
```

### 2. Get repository
```python
!rm -r machine-learning/
!git clone https://github.com/joneikholmkea/machine-learning
```

### 3. Set constants
```python
daysBack = 240       # how many days to look back when predicting price movement
lookAhead = 40       # predict price this many days in the future
dropRate = 0.2       # drop 20% of neurons to prevent overfitting
units_ = 120         # number of neurons
learningRate = 0.001
batchSize = 32
epochs_ = 4
```

### 4. Get training data from file
Convert from Pandas dataframe to NumPy array.
```python
dataset_train = pd.read_csv('Google_Stock_Price_Train.csv')
training_set = dataset_train.iloc[:, 1:2].values  # returns numpy array
```

### 5. Scale data using normalization
```python
sc = MinMaxScaler(feature_range=(0, 1))  # scales input to values between 0.0 and 1.0
training_set_scaled = sc.fit_transform(training_set)
```

### 6. Create X_train and y_train from the scaled data
```python
# Data structure with x timesteps and 1 output.
# Important question: how many days to look back? 10, 20...?
X_train = []
y_train = []
for i in range(daysBack, len(training_set) - lookAhead):
    X_train.append(training_set_scaled[i - daysBack:i, 0])
    if training_set[i + lookAhead, 0] - training_set[i, 0] > 0:
        y_train.append(1)  # price is higher
    else:
        y_train.append(0)  # price is lower
# X_train and y_train are lists and must be cast to numpy arrays
X_train = np.array(X_train)
y_train = np.array(y_train)
```

### 7. Reshape array from 2D to 3D
This lets you add other data later, if necessary.
```python
X_train = np.reshape(X_train, (X_train.shape[0], X_train.shape[1], 1))
# (rows, cols) -> (rows, cols, 1). The last 1 can be 2, 3, 4 etc. with more data,
# e.g. trading volume, high/low etc.
```

### 8. Create model
```python
model = Sequential()
# first LSTM layer with dropout regularization
model.add(LSTM(dropout=dropRate, units=units_, return_sequences=True, input_shape=(X_train.shape[1], 1)))
# input_shape is needed because each row has a certain number of columns of training data
# return_sequences=True signals that another LSTM layer follows
# dropout: each iteration turns off part (e.g. 20%) of the neurons in the current layer.
# This makes the model sparser, which forces it to learn without some neurons,
# and in turn makes it more robust when predicting unseen data.
model.add(LSTM(dropout=dropRate, units=units_, return_sequences=True))   # 2nd layer
model.add(LSTM(dropout=dropRate, units=units_, return_sequences=True))   # 3rd layer
model.add(LSTM(dropout=dropRate, units=units_, return_sequences=True))   # 4th layer
model.add(LSTM(dropout=dropRate, units=units_, return_sequences=False))  # 5th layer, must be False
model.add(Dense(1, activation="sigmoid"))
adam = Adam(learning_rate=learningRate)
model.compile(optimizer=adam, loss="binary_crossentropy", metrics=['accuracy'])
```

### 9. Train
```python
model.fit(X_train, y_train, batch_size=batchSize, epochs=epochs_, verbose=1)
# you should get accuracy > 50%. For the Google stock price I have reached ~72%
```

### 10. Prepare X_test for evaluation
Get new data the model has not seen before (test data download: link in the original).
```python
dataset_test = pd.read_csv('Google_Stock_Price_Test.csv')  # 20 days to be tested
dataset_total = pd.concat((dataset_train['Open'], dataset_test['Open']), axis=0)  # axis=0 stacks on top
# grab the last 300 entries: len(dataset_test)=20 + daysBack=240 + lookAhead=40 = 300
inputs = dataset_total[len(dataset_total) - len(dataset_test) - daysBack - lookAhead:].values
inputs = inputs.reshape(-1, 1)  # -1: numpy figures out the number of rows; 1 column
inputsScaled = sc.transform(inputs)  # keep the unscaled inputs to compare real prices for y_test
X_test = []
y_test = []
for i in range(0, len(dataset_test)):  # iterate over 20 financial days
    X_test.append(inputsScaled[i:i + daysBack, 0])
    if inputs[i + daysBack + lookAhead, 0] - inputs[i + daysBack, 0] > 0:
        y_test.append(1)
    else:
        y_test.append(0)
X_test = np.array(X_test)
y_test = np.array(y_test)
X_test = np.reshape(X_test, (X_test.shape[0], X_test.shape[1], 1))  # 2D -> 3D
```

### 11. Evaluate model
```python
model.evaluate(X_test, y_test, verbose=1)  # returns the accuracy
```

### 12. Predict a new single value
```python
# e.g. predict the price direction based on the first row of X_test
predictedPriceDirection = model.predict(X_test[0:1])
print(predictedPriceDirection)  # > 0.5 means the price will be higher, and vice versa
```

---

## Reinforcement Learning

### 0. Install framework
We use Gymnasium, a physical simulation tool.

1. Install miniconda.
2. In the terminal, create a new folder under your Python workspace, e.g. `gym`, and navigate into it.
3. Create a new conda environment (you may reuse an existing one): `conda create --name myenvironment`
4. Activate it: `conda activate myenvironment`
5. Run:
   ```bash
   conda install -c conda-forge box2d-py
   pip install gymnasium
   pip install "gymnasium[classic-control]"
   ```
6. Make a file called `test.py`:
   ```python
   import gymnasium as gym
   env = gym.make("LunarLander-v2", render_mode="human")
   observation, info = env.reset(seed=42)
   for _ in range(1000):
       action = env.action_space.sample()
       observation, reward, terminated, truncated, info = env.step(action)
       if terminated or truncated:
           observation, info = env.reset()
   env.close()
   ```
7. Run it with `python test.py`. You should see the app running. You are now ready to work out in the Gymnasium :-)

### 1. `1-playWithRandomData.py`
File 1 of 3. Workflow:
1. Run file 1 once.
2. Run file 2 and then file 3.
3. Repeat step 2 until you get a good result.

This file generates a number of random games and records the observations and following actions of each game. For later training in a DNN, the observations become input and the actions become labels. Games with a score above 10 are saved to file and used to train the DNN in the next file.

```python
import gym
import random
import numpy as np
from statistics import mean, median
from collections import Counter

LR = 1e-3
env = gym.make('CartPole-v0')
env.reset()
goal_steps = 200          # timesteps a game runs
score_requirement = 10    # timesteps a game needs to be accepted into the training set (50 is good)
initial_games = 10        # 1000 is good
numberOfData = 0          # only used to inspect the amount of data

def intial_population():
    traning_data = []
    scores = []
    accepted_scores = []  # scores of the games that made it, so we can print them
    for _ in range(initial_games):
        score = 0
        game_memory = []
        prev_observation = []
        observation = env.reset()  # reset the game
        for _ in range(goal_steps):
            # env.render()  # show the game on screen
            action = random.randrange(0, 2)  # number 0-1, "0 <= x < 2"
            observation, reward, done, info = env.step(action)  # run one timestep
            if len(prev_observation) > 0:
                # the previous observation is the one we react to now (action), hence the offset
                game_memory.append([prev_observation, action])
            prev_observation = observation
            score += reward
            if done:  # the pole has tipped too far to one side, and the game stops
                break
        if score >= score_requirement:  # save the game if it did well enough
            accepted_scores.append(score)
            for data in game_memory:  # move all data from game_memory into traning_data
                if data[1] == 1:
                    output = [0, 1]  # one-hot encoding
                elif data[1] == 0:
                    output = [1, 0]  # one-hot encoding
                traning_data.append([data[0].tolist(), output])  # this list is saved to file
        env.reset()
        scores.append(score)  # save the score even if the game wasn't accepted
    np.save('saved.npy', np.array(traning_data))  # save the selected games to file
    print('-----------------------------------------------')
    print('Number of accepted score: ' + str(len(accepted_scores)))
    print('Number of traning_data: ' + str(len(traning_data)))
    print('Average accepted score: ' + str(mean(accepted_scores)))
    print('Average score: ' + str(mean(scores)))
    print('Median score: ' + str(median(scores)))
    print('Max score: ' + str(max(scores)))
    print('Min score: ' + str(min(scores)))
    print('-----------------------------------------------')
    return traning_data

train = intial_population()

# inspect what was saved in traning_data
traningData = np.load('saved.npy', allow_pickle=True)
inputData = traningData[:, 0].tolist()
outputData = traningData[:, 1].tolist()
print('-----------------------------------------------')
print('See one input data: ' + str(inputData[0]))
print('See one output data: ' + str(outputData[0]))
print('-----------------------------------------------')
# to understand inputData, see: https://gym.openai.com/docs/
```

### 2. `2-trainingModel.py`
File 2 of 3. Trains the model on the latest game observations.
```python
from keras.models import Sequential
from keras.layers import Dense, Activation
from keras.callbacks import TensorBoard
from keras.models import load_model
from keras import optimizers
import numpy as np
# import matplotlib.pyplot as plt
from keras.optimizers import Adam
from pathlib import Path

traningData = np.load('saved.npy', allow_pickle=True)
inputData = traningData[:, 0].tolist()
outputData = traningData[:, 1].tolist()

my_file = Path("gamemodel.h5")
if my_file.is_file():
    model = load_model('gamemodel.h5')  # load an already trained model
    print('Model fundet')
else:
    # create a new model if none exists
    model = Sequential()
    model.add(Dense(10, input_dim=4, activation='tanh'))
    model.add(Dense(64, activation='tanh'))
    model.add(Dense(2, activation='softmax'))
    model.compile(loss='categorical_crossentropy', optimizer=Adam(lr=0.0001), metrics=['accuracy'])
    print('Ny model lavet, ingen model fundet...')

print(model.input)
# callback = TensorBoard(log_dir='./graphs', update_freq='epoch')
history = model.fit(inputData, outputData, verbose=2, epochs=20)  # , callbacks=[callback])
# print(history.history['acc'])  # same data as verbose=2 shows
model.save('gamemodel.h5')
```

### 3. `3-playWithModel.py`
File 3 of 3. Runs the game and generates new data, using the model to predict which action to take.
```python
from keras.models import Sequential, load_model
from keras.layers import Dense, Activation
from keras.callbacks import TensorBoard
from keras import optimizers
import numpy as np
from keras.optimizers import Adam
import gym
import random
from statistics import mean, median

model = load_model('gamemodel.h5')
env = gym.make('CartPole-v0')
env.reset()
goal_steps = 3000
env._max_episode_steps = 200  # default is 200
action = random.randrange(0, 2)  # the first action is random
scores = []
score = 0
traning_data = []
numberOfGames = 10
score_requirement = 20  # raise this step by step to make the model stronger
count = 0

for x in range(numberOfGames):
    env.reset()
    score = 0
    game_memory = []
    for t in range(goal_steps):
        env.render()  # show the game on screen
        observation, reward, done, info = env.step(action)  # first time random, then from the model
        prediction = model.predict(np.array([observation])).tolist()  # prediction used next time
        # print(prediction)  # [[0.48285746574401855, 0.5171425938606262]]
        indexOfGuess = prediction[0].index(max(prediction[0]))
        score += reward
        if indexOfGuess == 0:
            action = 0
            output = [1, 0]
        elif indexOfGuess == 1:
            action = 1
            output = [0, 1]
        if done:
            scores.append(score)
            env.close()
            break
        game_memory.append([observation, output])
        count = count + 1
    if score >= score_requirement:  # save the game if it did well enough
        for data in game_memory:
            traning_data.append([data[0].tolist(), data[1]])

np.save('saved.npy', np.array(traning_data))  # important: only saves if there is something to save
print('Average score', mean(scores))
print('Median score', median(scores))
print('Min score', min(scores))
print('Max score', max(scores))
print('Number of traning_data: ' + str(len(traning_data)))
```

---

## Self organizing map (SOM) Unsupervised Learning

### 1. Import
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import MinMaxScaler
from minisom import MiniSom
from pylab import bone, pcolor, colorbar, plot, show
```

### 2. Install MiniSom
```python
!pip install MiniSom  # the software that generates the map and does the organizing
```

### 3. Clone Git and get training data from file
```python
!git clone https://github.com/joneikholmkea/machine-learning
dataset = pd.read_csv('machine-learning/csv/Credit_Card_Applications.csv')
# class = 0 means the application was rejected, class = 1 means approved
X = dataset.iloc[:, :-1].values
y = dataset.iloc[:, -1].values
```

### 4. Scale data
```python
sc = MinMaxScaler(feature_range=(0, 1))
X = sc.fit_transform(X)
```

### 5. Training
The map starts with 10 x 10 = 100 random locations. During training, these locations are moved to best fit the data.
```python
# x and y are the map dimensions. input_len is the number of columns in X.
# sigma is the radius from the data point; nodes inside that circle are adjusted towards the winning node.
som = MiniSom(x=10, y=10, input_len=15, sigma=1.0, learning_rate=0.5)
som.random_weights_init(X)
som.train_random(data=X, num_iteration=100)
```

### 6. Visualize the result
```python
bone()                         # create empty window
pcolor(som.distance_map())     # mean inter-neuron distance from each node to its neighbours
colorbar()                     # legend
markers = ['o', 's']           # 'o' = circle, 's' = square
colors = ['r', 'g']            # 'r' = red, 'g' = green
for i, x in enumerate(X):
    w = som.winner(x)
    plot(w[0] + 0.5,
         w[1] + 0.5,
         markers[y[i]],                  # y=0 (rejected) -> circle, etc.
         markeredgecolor=colors[y[i]],   # y=0 -> red circle, otherwise green square
         markerfacecolor='None',
         markersize=10,
         markeredgewidth=2)
show()
```

### 7. Find the frauds
```python
mappings = som.win_map(X)
frauds = np.concatenate((mappings[(4, 3)], mappings[(2, 3)]), axis=0)
# these values are just examples: find the one or two brightest/whitest squares on YOUR plot,
# since each map is different
frauds = sc.inverse_transform(frauds)
```

### 8. Print the clients under suspicion
```python
print('Fraud Customer IDs')
for i in frauds[:, 0]:
    print(int(i))
```

---

## Hardware

### 1. Environments
In this course we use Google Colab to prepare data and train and evaluate models. It runs in the browser, with nothing to install.

**Use GPU to speed up Colab:** Runtime → Change runtime type → Hardware accelerator: GPU.

Alternative IDEs (Integrated Development Environments):
- [Jupyter Notebook](https://jupyter.org/), which runs locally in a browser (see #2)
- PyCharm. Similar to IntelliJ and free for students.

### 2. Run TensorFlow using Jupyter on a local machine
On macOS with M1 chip (*these steps are not yet verified*):

1. Install Conda and TensorFlow as shown here: https://developer.apple.com/metal/tensorflow-plugin/
2. Install pip: `python -m ensurepip`
3. Install Jupyter: `conda install -y jupyter`
4. Create a virtual Python environment called "tensorflow":
   `conda env create -f ~/Downloads/tensorflow-apple-metal.yml -n tensorflow`
5. To fix the error "Failed to get CPU frequency…", use this instead of `'adam'` or the current Adam optimizer:
   `from tensorflow.keras.optimizers.legacy import Adam`
6. Activate the new environment: `conda activate tensorflow`
7. This might be necessary:
   `python -m ipykernel install --user --name tensorflow --display-name "Python 3.9 (tensorflow)"`
8. Start Jupyter: `jupyter notebook`, and open localhost:8888 in a browser.
9. To exit the virtual environment: `conda deactivate`

### 3. How to use GPU for training a Keras model (Jupyter Notebook)
Using a GPU (Graphics Processing Unit) can speed up training. On a 2021 MacBook Pro 16" with M1 Pro chip, training with the GPU is more than twice as fast as with the CPU.

- Setup video for Mac: https://www.youtube.com/watch?v=_CO-ND1FTOU
- Similar video for Windows: https://www.youtube.com/watch?v=PnK1jO2kXOQ

### 4. Python: use webcam to predict
```python
import cv2

vid = cv2.VideoCapture(0)
while True:
    # capture the video frame by frame
    ret, frame = vid.read()
    # if needed, convert the frame to grayscale
    # gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    # add your model/prediction code here...
    cv2.putText(frame, 'It is a potato', (10, 100),
                cv2.FONT_HERSHEY_SIMPLEX, 4, (255, 255, 255), 4, 2)
    cv2.imshow('Camera feed', frame)  # display the resulting frame
    # 'q' is the quit button; you may use any key you like
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

vid.release()            # release the capture object after the loop
cv2.destroyAllWindows()  # destroy all windows
```

---
*Jon Eikholm, KEA 2026 · jone@ek.dk · Comments and feedback are welcome!*
