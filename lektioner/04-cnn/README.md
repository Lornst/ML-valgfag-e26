# Lektion 4: Convolutional Neural Networks (CNN)

Uge 38 · 15/9 2026

## Pensum-begreber
Convolution (filter/kernel) · max pooling · flatten · ImageDataGenerator (augmentation) · fully connected lag · softmax/categorical vs. sigmoid/binary

## Ressourcer
- [Online convolutional netværk (visualisering)](https://adamharley.com/nn_vis/cnn/2d.html)
- [Oversigt over CNN (billede)](https://drive.google.com/file/d/1Dg9cvQpwZP7xpu6tjUlxvfQ37PW-YpXw/view) · [kilde: MathWorks-video](https://www.mathworks.com/videos/introduction-to-deep-learning-what-are-convolutional-neural-networks--1489512765771.html)
- [Max pooling](https://computersciencewiki.org/index.php/Max-pooling_/_Pooling)
- [Google Sheet der forklarer CNN](https://docs.google.com/spreadsheets/d/1K9Lm6oY3HFH5Au3iw9zn8fB4spsG4AQ98XdS38TXwG0/edit)
- [Colab med 2-digit CNN](https://colab.research.google.com/drive/1mJgsMc9CTbyRVWKD-wcGVtG9hwNUatiY)
- CNN-delen af [DNN-guiden](../../guides/dnn-guide.md#cnn)

## Øvelse: CNN med bogstaver
[Original](https://docs.google.com/document/d/1OYNJpb_AC33w3tuSDH1J4sCapO_ksEylWedqHf7FOEQ/edit)

Videoer: [ImageDataGenerator](https://screenpal.com/watch/c0QUQ6V5oQ6) · [Convolution](https://screenpal.com/watch/c0QUQtV5olq) · [MaxPooling](https://screenpal.com/watch/c0QUQvV5olL) · [Deep Neural Network](https://screenpal.com/watch/c0QUQ8V5oDM) · [Predict](https://screenpal.com/watch/c0QU66V5oqc)

1. **Opgave 1:** lav en model der skelner mellem håndskrevne **A og B**. Hent billeder → forbered → byg → træn → evaluér. **Mindst 80 % accuracy.**
2. **Opgave 2:** tegn selv et "1" eller "2" (hvid på sort baggrund) og forudsig det.
3. **Opgave 3:** model til alle cifre 0–9.
4. **Opgave 4:** model der skelner kat fra hund.

Billeder ligger i [kursus-repoet](https://github.com/joneikholmkea/machine-learning).
