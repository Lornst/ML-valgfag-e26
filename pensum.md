# Pensum: begreber og hvor de hører til

## Minimumsspørgsmål til eksamen (fra skemaet)

Dem her skal du som minimum kunne svare på. Kolonnen til højre viser, hvor begrebet bliver gennemgået.

| Begreb | Hvor |
|---|---|
| Hvad er en Deep Neural Network-model? | L1, L2, [DNN-guide](guides/dnn-guide.md) |
| Input / output | L1 (simulator), L12 (Habit Arena trin 11–12) |
| Vægte | L1, L3, L12 |
| Bias | L1, L12 (bias = input der altid er 1, med sin egen vægt) |
| Hidden layer | L1, L2 |
| Forward propagation | L1 (simulatorens "Forward Propagation"-knap), L3 |
| Summeringsfunktion (Σ) | L3 (`v = 1*b + x1*w1 + x2*w2 ...`), L12 trin 12 |
| Aktiveringsfunktion, og findes der forskellige? | L1–L3 (sigmoid, ReLU, tanh, softmax, GELU) |
| Target | L3, L12 trin 13 |
| Error | L3 (`error = d − y`), L12 trin 13 |
| Backpropagation | L3 ([Backprop med ReLU](lektioner/03-backprop-deploy/backprop-relu.md), XOR step-by-step) |
| Gradient | L3 (lokale gradienter δ) |
| Learning rate (η) | L3, L12 trin 14 |
| Momentum (α) | L3, L12 trin 17–18 |
| Hvordan udregnes en ny vægt? | L3: `w(n+1) = w(n) + α·w(n−1) + η·δ(n)·y` |

## Intro-begreber (L1: "What is Machine Learning")

AI vs. ML vs. deep learning · supervised vs. unsupervised · klassifikation (forudsiger en label) vs. regression (forudsiger en mængde) · clustering · hvordan ved man, om en model er trænet korrekt (test-data, accuracy) · overfitting

## Emneoversigt fra "ML Opsummering" (recap-dokumentet, L13)

Lærerens egen liste over emner, du skal kunne demonstrere. "mangler" står i originaldokumentet.

| # | Emne | Hvad du skal kunne | Lektion |
|---|---|---|---|
| 1 | DNN fundamentals, forward prop, aktiveringsfunktioner | Demonstrér neuroner, lag, vægte, bias, ReLU i DNN-simulatoren | 1 |
| 2 | Backpropagation og træning | Gradienter, learning rate, momentum, loss, nye vægte (AND/XOR) | 3 |
| 3 | Hands-on DNN-træning *(mangler)* | Logiske gates i simulatoren + DNN i Python på CSV-data | 1–2 |
| 4 | CNN-arkitektur | Conv2D, MaxPool2D, Flatten, ImageDataGenerator | 4 |
| 5 | Billedklassifikation med CNN | Bogstaver, grøntsager med prætrænet model | 4–5 |
| 6 | YOLO object detection | Træn YOLOv9/v11 på custom dataset og forklar | 6 |
| 7 | Word embeddings | Hvordan de virker, trænes og bruges i LLM'er | 7–8 |
| 8 | Self-attention, transformers, nanoGPT *(nanoGPT mangler)* | Q/K/V-mekanismen | 7 |
| 9 | Beslutningstræer og XGBoost | Træn XGBoost på f.eks. bankkunder | 9–10 |
| 10 | Unsupervised: k-means og SOM *(mangler)* | K-means på datasæt, SOM-visualisering | 10 |
| 11 | Model transfer med ONNX *(mangler)* | Keras → ONNX → Python/Spring Boot med ONNX Runtime | 9 |
| 12 | RAG | Colab fra L11, evt. LM Studio + AnythingLLM | 11 |

## Andre begreber pr. emne

- **DNN i praksis (L2):** pandas DataFrame, `dropna`, X/y-split, one-hot (`get_dummies`), `StandardScaler`, train/test-split, loss-funktioner (`binary_crossentropy` / `categorical_crossentropy` / `mse`), epochs, accuracy, confusion matrix, gem/indlæs model
- **CNN (L4–5):** filter/kernel, max pooling, flatten, image augmentation, color channels, transfer learning, ResNet, ConvNeXt, `layer.trainable = False`
- **YOLO (L6):** bounding boxes, annotering (Roboflow), precision (P), recall (R), mAP50
- **Sekvenser/GPT (L7):** RNN hidden state, vanishing gradient → LSTM, GRU, one-hot vs. dense embeddings, Word2Vec (CBOW, skip-gram), positional embedding, Q/K/V, causal mask, transformer block, fine-tuning vs. træning fra bunden
- **LLM-brug (L8):** parametre/modelstørrelse, kvantisering (4-bit, GGUF, MLX), temperature, top-k, top-p, OpenAI-kompatibelt API, system prompt
- **Træer (L9–10):** decision tree, boosting (XGBoost), ONNX, Netron, OrtEnvironment/OrtSession
- **Unsupervised (L10):** self-organizing map (MiniSom, winner node, distance map), k-means clustering
- **Reinforcement learning (L10, valgfrit):** cart-pole / inverteret pendul
- **RAG (L11):** retrieval + generation, LM Studio + AnythingLLM
- **Statistik (L12):** middelværdi som baseline, afvigelse, kovarians, varians, standardafvigelse, Pearsons r (korrelation ≠ kausalitet), min-max-skalering
