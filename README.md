# Maskinlæring – valgfag, efterår 2026 (EK)

Overblik over kurset, bygget ud fra holdskemaet og de dokumenter, det linker til.

| | |
|---|---|
| Lærer | Jon Eikholm (jone@ek.dk) |
| Kursus-ID | DAT-GBG-V4-E26-maclea-H1-DA |
| Periode | 25/8 – 15/12 2026, tirsdage 12:30–15:45 |
| Lokale | Guldbergsgade 29N, E348 |
| Omfang | 10 ECTS (ca. 13 timer/uge inkl. undervisning) |

## ⏰ Vigtige datoer

| Hvad | Hvornår |
|---|---|
| Obligatorisk 1 (YOLO) | Frist 13/10 2026 |
| **Obligatorisk 2 = eksamensprojekt** | **18/12 2026 kl. 12:00** (Wiseflow) |
| Mundtlig eksamen | 5.–8. januar 2027 |

Begge obligatoriske afleveringer skal være godkendt, før du må gå til eksamen. → [eksamen/](eksamen/README.md)

## Struktur

```
README.md                ← denne fil
pensum.md                ← begreb → hvilken lektion det hører til
vaerktoejer.md           ← simulator, LNN, Colab, LM Studio ...
eksamen/                 ← eksamensformat, krav, spørgsmål, projektidéer
obligatoriske/           ← obligatorisk 1 og 2
guides/                  ← Jons guides (DNN, Keras→webserver, ONNX→Java)
lektioner/NN-emne/       ← én mappe pr. lektion: ressourcer + opgaver
```
## Indholdsfortegnelse: lektioner

### [1. Klassifikation og intro til DNN](lektioner/01-intro-dnn/README.md) (uge 35, 25/8)
- **Emner:** AI vs. ML vs. deep learning · supervised/unsupervised · klassifikation vs. regression · neuron, vægt, bias, lag · forward propagation · logiske gates
- **Materialer:** [What is Machine Learning (noter)](lektioner/01-intro-dnn/hvad-er-ml.md) · ML-oversigt og ML-stak (billeder) · video om logiske gates · DNN-simulator · LNN live-opgaver
- **Opgaver:**
  1. DNN-simulator: AND, OR, XOR
  2. DNN-simulator: James McCaffrey (forudsig "Dem")
  3. Python/Keras: AND, OR, XOR
  4. Python/Keras: James McCaffrey → *aflevér screenshot*

### [2. DNN i Python](lektioner/02-dnn-python/README.md) (uge 36, 1/9)
- **Emner:** hele ML-pipelinen: data → dropna → X/y → one-hot → skalering → split → model → træn → evaluér → forudsig → gem
- **Materialer:** DNN Simulator Basic (video) · Jons NAND-video · [DNN-guide](guides/dnn-guide.md) · CSV-filer · 10 trin-videoer
- **Opgaver:**
  1. Kunde bliver eller ej? → *aflevér screenshot på ITSLearning*
  2. Ekstra: forudsig karakterer (Kaggle)
  3. Ekstra: freestyle-datasæt

### [3. Backpropagation og deploy](lektioner/03-backprop-deploy/README.md) (uge 37, 8/9)
- **Emner:** backpropagation · gradient (δ) · learning rate · momentum · afledt sigmoid · ReLU · Flask-deploy
- **Materialer:** [Backprop med ReLU (regneeksempel)](lektioner/03-backprop-deploy/backprop-relu.md) · XOR step-by-step · [Keras til webserver-guide](guides/keras-til-webserver.md) · XGBoost-demo
- **Opgaver:**
  1. Deploy en ML-model til en Flask-webserver → *aflevér screenshots på ITSLearning*

### [4. CNN](lektioner/04-cnn/README.md) (uge 38, 15/9)
- **Emner:** convolution/filter · max pooling · flatten · ImageDataGenerator · augmentation
- **Materialer:** online CNN-visualisering · CNN-oversigt + MathWorks-video · max pooling · Google Sheet om CNN · Colab: 2-digit CNN · 5 videoer · [DNN-guide: CNN](guides/dnn-guide.md#cnn)
- **Opgaver:**
  1. Skeln mellem A og B (≥ 80 % accuracy)
  2. Forudsig dit eget tegnede tal
  3. Alle cifre 0–9
  4. Kat vs. hund

### [5. CNN med prætrænede modeller](lektioner/05-cnn-resnet/README.md) (uge 39, 22/9)
- **Emner:** transfer learning · ResNet · ConvNeXt · `layer.trainable = False` · webcam-inferens med OpenCV
- **Materialer:** ResNet-Colab · LNN-øvelser · [Kør YOLO/Python lokalt](lektioner/05-cnn-resnet/koer-yolo-lokalt.md) · videoguide (kat og hund)
- **Opgaver:**
  1. Grøntsagsscanner, 15 grøntsager (≥ 51 %, prætrænet model)
  2. Kamera: live-forudsigelse lokalt

### [6. YOLO](lektioner/06-yolo/README.md) (uge 40, 29/9)
- **Emner:** object detection · bounding boxes · annotering · precision, recall, mAP50
- **Materialer:** demo med YOLOv9 · ML-quiz · Roboflow-workflow
- **Opgaver:**
  1. ⭐ [Obligatorisk 1: træn YOLOv11](obligatoriske/obligatorisk-1-yolo.md), frist 13/10
  2. Fælles datasæt i timen (droppet)

### [7. RNN, embeddings, self-attention og GPT](lektioner/07-gpt/README.md) (uge 41, 6/10)
- **Emner:** RNN/hidden state · LSTM/GRU · word embeddings (Word2Vec, CBOW, skip-gram) · self-attention (Q/K/V) · causal mask · transformer · nanoGPT · fine-tuning
- **Materialer:** Word2Vec-blog · TF Embedding Projector · king/queen-demo · self-attention-sheet · [Mini GPT-videoer (18 stk.)](lektioner/07-gpt/mini-gpt-videoer.md) · forbedret nanoGPT (Colab) · NumPy-forklaring · lektionsprogram
- **Opgaver:**
  1. Simulationsværktøj: lær et ord på 7+ bogstaver
  2. nanoGPT på ny tekst (loss < 4.0)
  3. Finetune Llama 3.2 3B (3 dele)

### [8. Lokale LLM'er (LM Studio)](lektioner/08-lokale-llm/README.md) (uge 43, 20/10)
- **Emner:** modelstørrelse · kvantisering (GGUF/MLX) · temperature, top-k, top-p · hvorfor lokale LLM'er · OpenAI-kompatibelt API
- **Materialer:** Jons video (LLM lokalt) · finetuning-artikel · GPT-finetuning (OneDrive) · ekstra: GPT-arkitektur, ordvektorer, CBOW-video, Jupyter-notebook · quiz
- **Opgaver:**
  1. Kør Qwen 0.8B med "de 3 prompts"
  2. Eksperimentér med sampling-parametre
  3. Sammenlign 0.8B, 4B og 9B
  4. Byg en AI-drevet hjemmeside (+ ngrok)

### [9. Beslutningstræer og ONNX](lektioner/09-trees-onnx/README.md) (uge 44, 27/10)
- **Emner:** decision tree · ONNX · tf2onnx · ONNX Runtime i Java
- **Materialer:** beslutningstræ-slides · Colab: AND + ONNX · ONNX getting started + video · Netron · bankkunder (Colab) · Spring-projekt · [ONNX i Java Spring-guide](guides/onnx-java-spring.md)
- **Opgaver:**
  1. LNN-opgaver med beslutningstræer
  2. Keras → ONNX → Spring Boot
  3. Ekstra: bankkunder til ONNX

### [10. Boosting og unsupervised learning](lektioner/10-boosting-unsupervised/README.md) (uge 45, 3/11)
- **Emner:** boosting/XGBoost · self-organizing maps · k-means · (reinforcement learning, valgfrit)
- **Materialer:** boosting-slide · XGBoost-kode · SOM-tegninger + artikel · farve-Colab · kreditkortdata · Spotify-datasæt · cart-pole-videoer
- **Opgaver:**
  1. SOM: indkøbsmønstre
  2. SOM: eget datasæt
  3. Spotify: k-means på dine egne playlister

### [11. RAG](lektioner/11-rag/README.md) (uge 46, 10/11)
- **Emner:** retrieval + generation · lokal LLM + dokumentsøgning
- **Materialer:** dagens kode + forrige kode (Colab) · RAG med LM Studio/AnythingLLM (video) · RAG-notebook
- **Opgaver:**
  1. Aflevér GitHub-link på ITSLearning
- **Snak om eksamensformatet**

### [12. Habit Arena](lektioner/12-habit-arena/README.md) (uge 47, 17/11)
- **Emner:** baseline (middelværdi) · kovarians, std, Pearsons r · lineær forudsigelse · én neuron: vægtet sum, error, vægtopdatering, epoch, momentum
- **Materialer:** slides · GitHub: habit-arena
- **Opgaver:**
  1. LNN trin 1–10 (mean → Pearson)
  2. LNN trin 11–18 (neuron → momentum)
  3. Kør arenaen og sammenlign modellerne

### [13. Recap og eksamensprojekt](lektioner/13-recap/README.md) (uge 48–51)
- **Emner:** repetition af hele pensum ([pensum.md](pensum.md))
- **Materialer:** ML-quiz · ML Opsummering · grupper · [projektidéer](eksamen/README.md#projektidéer-fra-lærerens-side)
- **Opgaver:**
  1. ⭐ [Obligatorisk 2 / eksamensprojekt](eksamen/README.md#eksamensprojekt--obligatorisk-2), **18/12 kl. 12:00**
- **Uge 51:** eksamensforberedelse
## Lektioner

| # | Uge | Dato | Emne | Opgaver |
|---|---|---|---|---|
| 1 | 35 | 25/8 | [Klassifikation, intro til DNN](lektioner/01-intro-dnn/README.md) | DNN-simulator + Python (AND/OR/XOR, McCaffrey) |
| 2 | 36 | 1/9 | [DNN i Python](lektioner/02-dnn-python/README.md) | DNN med data fra CSV (kundefrafald) |
| 3 | 37 | 8/9 | [Backpropagation + deploy](lektioner/03-backprop-deploy/README.md) | Model til Flask-webserver |
| 4 | 38 | 15/9 | [CNN](lektioner/04-cnn/README.md) | CNN med bogstaver / cifre / kat-hund |
| 5 | 39 | 22/9 | [CNN: prætrænede modeller](lektioner/05-cnn-resnet/README.md) | Grøntsagsscanner med ResNet |
| 6 | 40 | 29/9 | [YOLO](lektioner/06-yolo/README.md) | **Obligatorisk 1** |
| 7 | 41 | 6/10 | [RNN, embeddings, self-attention, nanoGPT](lektioner/07-gpt/README.md) | nanoGPT på ny tekst, finetune Llama |
| – | 42 | – | Efterårsferie | |
| 8 | 43 | 20/10 | [Lokale LLM'er (LM Studio)](lektioner/08-lokale-llm/README.md) | Sammenlign modeller, AI-hjemmeside |
| 9 | 44 | 27/10 | [Beslutningstræer + ONNX](lektioner/09-trees-onnx/README.md) | Model fra Colab ind i Spring Boot |
| 10 | 45 | 3/11 | [Boosting + unsupervised (SOM, k-means)](lektioner/10-boosting-unsupervised/README.md) | SOM-opgave, Spotify k-means |
| 11 | 46 | 10/11 | [RAG](lektioner/11-rag/README.md) | GitHub-link på ITSLearning |
| 12 | 47 | 17/11 | ["Personlig helper": Habit Arena](lektioner/12-habit-arena/README.md) | Mean, Pearson, én neuron |
| 13 | 48 | 24/11 | [Recap + start på eksamensprojekt](lektioner/13-recap/README.md) | **Obligatorisk 2** |
| – | 49–51 | 1/12–15/12 | Arbejde på eksamensprojekt, eksamensforberedelse | |

## Kilder

- Holdskema: kopi af "Machine Learning valgfag efterår 2026" (Google Docs)
- Kursus-repo: https://github.com/joneikholmkea/machine-learning
- Feedback til underviser: https://forms.gle/UJHJSLxeucujDMwN8

> ⚠️ Der kan komme ændringer i planen undervejs. Tjek altid originalskemaet.
