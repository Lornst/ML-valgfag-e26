# Jons Deep Neural Network-guide: oversigt

Kondenseret version af [Jon's Deep Neural Network Guide](https://docs.google.com/document/d/1FNqbPIte9t2wwo3CRLtQHv8Gx9ihQNZ3VEHbY7YBWWs/edit). Den fulde kode med alle forklaringer står i originalen. Her er trinene og nøglelinjerne.

Du skal selv beslutte: input-kolonner (X), output-kolonne(r) (y), type af ML, antal output-neuroner, antal hidden layers, loss-funktion, learning rate, antal epochs, og så træne og evaluere på usete data.

Tip: `print()` efter hvert trin. `df.iloc[0:5,:]` viser de første 5 rækker af en DataFrame, og `arr[0:6,0:4]` et udsnit af et NumPy-array.

## DNN (supervised)

| # | Trin | Nøglekode |
|---|---|---|
| 1–2 | Imports | numpy, pandas, seaborn, sklearn (`train_test_split`, `StandardScaler`, `confusion_matrix`), keras (`Sequential`, `Dense`, `Adam`), pickle |
| 3 | Klon repo | `!git clone https://github.com/joneikholmkea/machine-learning` |
| 4–5 | Hent og kig på data | `df = pd.read_csv(...)`, `df.head()` |
| 6 | Manglende data | `df.isnull().sum()`, `df.dropna(inplace=True)` |
| 7 | X og y | `X = df.iloc[:, 5:12]`, `y = df.iloc[:, -1]` (stort X = matrix, lille y = vektor) |
| 8 | One-hot + NumPy | `X = pd.get_dummies(X)`, `columnNames = list(X.columns)`, `X = X.values` |
| 9 | Skalér | `StandardScaler().fit_transform(X)` (mean 0, std 1). Bruges hvis data ligger uden for ca. −10…10. Gem scaleren med `dump(...)` til webserveren. |
| 10 | Split | `train_test_split(X, y, test_size=0.2, random_state=42)` |
| 11 | Model | `Dense(4,'relu')` ×3 → `Dense(1,'sigmoid')`, `Adam(learning_rate=0.001)` |
| 12 | Træn | `model.fit(X_train, y_train, epochs=100)` |
| 13 | Loss-kurve | `sns.lineplot(...model.history.history['loss'])` |
| 14 | Evaluér | `model.evaluate(X_test, y_test)` |
| 15 | Confusion matrix | `y_pred > 0.5` → `confusion_matrix(y_test, y_pred)` |
| 16 | Forudsig én værdi | 2D-array i samme kolonnerækkefølge → `scaler.transform(...)` → `model.predict(...)` |
| 17–18 | Gem og indlæs | `model.save('my_model.h5')`, `load_model(...)` |

**Valg af loss:** `binary_crossentropy` til 2 klasser · `categorical_crossentropy` til flere klasser · `mse` til regression. `metrics=['accuracy']` kun til klassifikation.

**Confusion matrix:** `[[TN FP] [FN TP]]`. Øverst til venstre = korrekte 0'ere, nederst til højre = korrekte 1'ere.

## CNN

| # | Trin | Nøglepunkt |
|---|---|---|
| 1–2 | Imports og billeder | `Conv2D`, `MaxPool2D`, `Flatten`, `Dense`, `ImageDataGenerator`. Klon repoet. |
| 3 | Konstanter | `targetSize=28`, `no_of_filters`, `color='grayscale'`/`'rgb'`, `classMode='categorical'`/`'binary'` |
| 4 | Augmentation | `rescale=1./255`, shear, zoom, rotation, width/height shift. Gør modellen robust og mindsker overfitting. Test-generatoren bruger kun rescale. |
| 5 | Training set | `flow_from_directory(...)`. `class_indices` viser, hvilken klasse er 0 og hvilken er 1. Labels udledes af mappestrukturen. |
| 6 | Conv-lag | `Conv2D(filters, kernel_size=3, relu, input_shape=[28,28,1])` → `MaxPool2D(pool_size=2, strides=2)` → `Flatten()` |
| 7 | Dense + compile | Som DNN trin 11 |
| 8 | Træn | `model.fit(x=training_set, epochs=4, validation_data=test_set)` |
| 9 | Evaluér | `model.evaluate(test_set)` |
| 10 | Forudsig ét billede | `load_img` (samme parametre) → `img_to_array` → `np.expand_dims(axis=0)` → `predict(img/255.0)` |

## RNN (LSTM)
Aktiekurs-eksempel (Google stock): `daysBack=240`, `lookAhead=40`, `MinMaxScaler(0,1)`, byg X/y med glidende vindue (y = stiger/falder), reshape til 3D `(rows, cols, 1)`, 5 LSTM-lag med dropout (`return_sequences=True` på alle undtagen det sidste) → `Dense(1, sigmoid)`. Ca. 72 % accuracy er muligt.

## Reinforcement learning
Gymnasium (conda + `box2d-py`, `gymnasium[classic-control]`). CartPole i 3 filer: (1) spil tilfældigt og gem gode spil (score ≥ krav) som observation → handling (one-hot), (2) træn en DNN på dem, (3) spil med modellen og gem nye gode spil. Gentag 2–3.

## SOM
`MiniSom(x=10, y=10, input_len=15, sigma=1.0, learning_rate=0.5)` på `Credit_Card_Applications.csv`, skaleret med `MinMaxScaler`. `random_weights_init` → `train_random(100)` → visualisér `distance_map()` (lyse felter = afvigere) → `win_map` → `inverse_transform` → print kunde-ID'er under mistanke for svindel.

## Hardware
- **Colab GPU:** Runtime → Change runtime type → GPU
- **Lokalt:** Jupyter Notebook eller PyCharm (gratis for studerende). Mac M1: tensorflow-metal-plugin, og evt. `tensorflow.keras.optimizers.legacy.Adam`.
- **Webcam-forudsigelse:** `cv2.VideoCapture(0)` i en løkke → forudsig pr. frame → `cv2.putText(...)` → `q` afslutter.
