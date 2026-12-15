# Machine Learning Opsummering

> Konverteret fra Google Docs. Se [originalen](https://docs.google.com/document/d/1tCARRviqxV-EUrgJ1POgoat2RExmQldD5MhBeGJ4P8E/edit). "mangler" står i originalen.

1. **Deep Neural Network fundamentals + forward propagation og aktiveringsfunktioner.** Brug [DNN-simulatoren](https://dnn.jakup.dk/) og [Jons Deep Neural Network Guide](../../guides/dnn-guide.md) til at demonstrere neuroner, lag, vægte, bias, forward propagation og aktiveringsfunktioner som ReLU. ([Lektion 1](../01-intro-dnn/README.md))

2. **Backpropagation og træningsprocessen.** Brug DNN-simulatoren og backpropagation-slides (AND/XOR) til at forklare gradienter, learning rate, momentum, loss-funktion og hvordan nye vægte beregnes. ([Lektion 3](../03-backprop-deploy/README.md))

3. **Hands-on DNN-træning.** Lav øvelser i DNN-simulatoren med logiske gates (AND, OR, XOR, NAND), og træn en DNN i Python på data fra CSV-filer i Google Colab. ([Lektion 2](../02-dnn-python/README.md)) *mangler*

4. **Convolutional Neural Networks (CNN): arkitektur og lag.** Brug det [online convolutional network](https://adamharley.com/nn_vis/cnn/2d.html) og kursusmaterialet til at forklare CNN-arkitektur, inklusive Conv2D, MaxPool2D, Flatten og ImageDataGenerator. ([Lektion 4](../04-cnn/README.md))

5. **Billedklassifikation med CNN.** Gennemgå øvelserne med [bogstaver](../04-cnn/opgave-cnn-bogstaver.md) og [genkendelse af grøntsager](../05-cnn-resnet/opgave-groentsagsscanner-resnet.md) med prætrænede modeller i Colab.

6. **YOLO object detection.** Træn YOLOv9 eller YOLOv11 (Colab) på et custom dataset og forklar. ([Lektion 6](../06-yolo/README.md))

7. **Word embeddings.** Forklar, hvordan word embeddings virker ([Link1](https://tomytjandra.github.io/blogs/python/natural-language-processing/gensim/2020/04/24/understanding-word2vec-with-gensim-and-elang.html), [Link2](https://projector.tensorflow.org/)), hvordan de trænes, og hvilken rolle de spiller i LLM'er. ([Lektion 7](../07-gpt/README.md))

8. **Self-attention, transformers og nanoGPT.** Gennemgå self-attention-mekanismen for at forstå fundamentet for moderne transformerbaserede modeller. Ekstra: demonstrér nanoGPT-øvelserne i Colab. *mangler*

9. **Decision trees og XGBoost.** Forklar decision trees, og brug Python-koden fra lektion 9 til at træne XGBoost på et datasæt som BankCustomers. ([Lektion 9](../09-trees-onnx/README.md), [Lektion 10](../10-boosting-unsupervised/README.md))

10. **Unsupervised learning: k-means-clustering og Self-Organizing Maps (SOM).** Afprøv k-means-clustering på det givne datasæt, og gennemgå [SOM-opgaven](../10-boosting-unsupervised/opgave-som.md) og visualiseringerne fra lektion 10. *mangler*

11. **Model transfer med ONNX.** Eksportér en trænet Keras-model til ONNX-format (Colab), og implementér den i Python eller Java Spring Boot med ONNX Runtime. ([Lektion 9](../09-trees-onnx/README.md), [guide](../../guides/onnx-java-spring.md)) *mangler*

12. **Retrieval Augmented Generation (RAG).** Implementér RAG med Colab-notebooken fra lektion 11, evt. sammen med LM Studio og AnythingLLM. ([Lektion 11](../11-rag/README.md))
