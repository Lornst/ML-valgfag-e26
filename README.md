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
 
## Lektioner
 
| # | Uge / dato | Emne | Hvad lektionen indeholder | Opgaver |
|---|---|---|---|---|
| 1 | 35 · 25/8 | [Klassifikation, intro til DNN](lektioner/01-intro-dnn/README.md) | <sub>Hvad er ML (AI vs. ML vs. deep learning, supervised/unsupervised, klassifikation vs. regression). Neuroner, vægte, bias og lag. Forward propagation i DNN-simulatoren. Logiske gates som første klassifikationsproblem.</sub> | [Simulator: AND/OR/XOR](https://docs.google.com/document/d/1OHC7-XYqs3yjxj9DnBKqBofyBB_rS0QceL-lBRAbUo0/edit) · [Simulator: McCaffrey](https://docs.google.com/document/d/11tZXr-dXhXkSlXiX2LfWWFIvqmBsH2uFhkaZIOCXYOQ/edit) · [Keras: AND/OR/XOR](https://docs.google.com/document/d/1XitRJ-wDaC5sI0gtZExHJkipJ4LaiAyDkrXMR-poHvM/edit) · [Keras: McCaffrey](https://docs.google.com/document/d/1slBsqh6FAm2qxcQ-dB3sWr6ovz0Q1AjkumJyNrxN-8w/edit) (*aflevér screenshot*) |
| 2 | 36 · 1/9 | [DNN i Python](lektioner/02-dnn-python/README.md) | <sub>Hele pipelinen i Keras på rigtige data: indlæs CSV, fjern manglende data, X/y, one-hot (`get_dummies`), `StandardScaler`, train/test-split, træn, evaluér, confusion matrix, forudsig, gem model. Jons DNN-guide og 10 trin-videoer.</sub> | [Kunde bliver eller ej?](https://docs.google.com/document/d/1WprDzr0s8U5zhPn0LcIx8eGCoyIArnY5bZyp6EMUTZQ/edit) (*aflevér*) · Ekstra: karakterforudsigelse, freestyle-datasæt (samme dokument) |
| 3 | 37 · 8/9 | [Backpropagation + deploy](lektioner/03-backprop-deploy/README.md) | <sub>Backprop regnet i hånden med ReLU: error, lokale gradienter, ny vægt med learning rate og momentum. XOR step-by-step (hvorfor den afledte sigmoid er nødvendig). XGBoost-demo. Deploy af Keras-model til Flask i Ubuntu/Docker.</sub> | [Deploy en model til Flask-webserver](https://docs.google.com/document/d/12fji7mE2FjJ_A7g9PzXw4Axg0Vrnzdm7pvRsrZniKf0/edit) (*aflevér screenshots*) · [guide](guides/keras-til-webserver.md) |
| 4 | 38 · 15/9 | [CNN](lektioner/04-cnn/README.md) | <sub>Convolution (filtre), max pooling, flatten, fully connected lag. Image augmentation med `ImageDataGenerator`. Visualisering online og i Google Sheet. Colab med 2-digit CNN.</sub> | [CNN med bogstaver](https://docs.google.com/document/d/1OYNJpb_AC33w3tuSDH1J4sCapO_ksEylWedqHf7FOEQ/edit): A vs. B (≥ 80 %) · eget tegnet tal · cifre 0–9 · kat vs. hund |
| 5 | 39 · 22/9 | [CNN: prætrænede modeller](lektioner/05-cnn-resnet/README.md) | <sub>Transfer learning med ResNet (frys lag), ConvNeXt som stærkere alternativ. Kør Python/TensorFlow lokalt. Live-forudsigelse fra webcam med OpenCV.</sub> | [Grøntsagsscanner med ResNet](https://docs.google.com/document/d/15eqDk3gq2yArOUoPHQ20oB4Ha5pF9lR4zaFY-HKCelU/edit): 15 klasser (≥ 51 %) + kamera-forudsigelse lokalt |
| 6 | 40 · 29/9 | [YOLO](lektioner/06-yolo/README.md) | <sub>Object detection med bounding boxes. Træning af YOLOv9/v11 på custom datasæt. Annotering i Roboflow. Metrikker: precision, recall, mAP50. ML-quiz.</sub> | ⭐ [**Obligatorisk 1**](https://docs.google.com/document/d/1jfw2QdF73hqPYgy4KclbCjXrxRNYflm6LTP4mfp0rFE/edit) (frist 13/10): P > 0.5, R > 0.3, mAP50 > 0.2 · [noter](obligatoriske/obligatorisk-1-yolo.md) |
| 7 | 41 · 6/10 | [RNN, embeddings, self-attention, nanoGPT](lektioner/07-gpt/README.md) | <sub>RNN og hidden state, LSTM/GRU. Word embeddings: one-hot → dense, Word2Vec (CBOW, skip-gram), king − man + woman = queen. Self-attention (Q/K/V, softmax, causal mask). nanoGPT bygget i 8 blokke. Fine-tuning vs. træning fra bunden.</sub> | [Lektionsprogram med alle øvelser](https://joneikholm.dk/ML_spring26/Lektion7/program.html): lær et ord på 7+ bogstaver (pkt. 3) · nanoGPT på ny tekst, loss < 4 (pkt. 8) · finetune Llama 3.2 3B (pkt. 9) · [Mini GPT-videoer](lektioner/07-gpt/mini-gpt-videoer.md) |
| – | 42 | Efterårsferie | | |
| 8 | 43 · 20/10 | [Lokale LLM'er (LM Studio)](lektioner/08-lokale-llm/README.md) | <sub>Kør LLM'er lokalt (Qwen 0.8B/4B/9B), kvantisering (GGUF/MLX). Hvorfor lokalt: privatliv, GDPR, pris. Sampling: temperature, top-k, top-p. OpenAI-kompatibelt API, system prompt, chathistorik. Ekstra: GPT-arkitektur og word embeddings.</sub> | [Lektionsprogram med alle øvelser](https://joneikholm.dk/ml/Lektion8/program.html): de 3 prompts · sampling-parametre · sammenlign modelstørrelser · byg AI-hjemmeside (+ ngrok) · [quiz](https://joneikholm.dk/ML_spring26/Lektion8/quiz.html) |
| 9 | 44 · 27/10 | [Beslutningstræer + ONNX](lektioner/09-trees-onnx/README.md) | <sub>Beslutningstræer (slides og LNN). Model transfer: Keras → ONNX med `tf2onnx`, inspicér i Netron, forudsig i Java Spring Boot med ONNX Runtime (OrtEnvironment → OrtSession → OnnxTensor → `run`). Bankkunde-eksempel.</sub> | [LNN-træopgaver](http://lnn.flowclass.dk/) · [AND-model i Spring Boot (video)](https://go.screenpal.com/watch/cZfbFEVsPV4) + [guide](guides/onnx-java-spring.md) · ekstra: [bankkunder til ONNX (video)](https://go.screenpal.com/watch/cZfb31VsPAY) |
| 10 | 45 · 3/11 | [Boosting + unsupervised](lektioner/10-boosting-unsupervised/README.md) | <sub>Tree boosting og XGBoost på nyt datasæt. Unsupervised: self-organizing maps (MiniSom, distance map, find svindel i kreditkortdata) og k-means-clustering. Valgfrit: reinforcement learning (cart-pole, inverteret pendul).</sub> | [SOM-opgave](https://docs.google.com/document/d/1jyx4DlPkU_1vwQXeZDaUNDf_LJgLXJUyJStV12Ji2p4/edit): indkøbsmønstre + eget datasæt · [Spotify-øvelse med k-means](lektioner/10-boosting-unsupervised/README.md#spotify-øvelse) |
| 11 | 46 · 10/11 | [RAG](lektioner/11-rag/README.md) | <sub>Retrieval Augmented Generation: hent relevante dokumenter og giv dem som kontekst til en LLM. Colab-kode samt LM Studio + AnythingLLM. Snak om eksamensformatet.</sub> | [RAG-notebook](https://colab.research.google.com/drive/1hPdjWl-DqKXVnSkp2JC2JKfm0WlDMOsf) → aflevér GitHub-link på ITSLearning |
| 12 | 47 · 17/11 | ["Personlig helper": Habit Arena](lektioner/12-habit-arena/README.md) | <sub>Forudsig humør ud fra vaner med 3 modeller: middelværdi (baseline), Pearsons r (kovarians, std, regressionslinje) og én neuron (vægtet sum, bias, error, vægtopdatering, epochs, momentum). God repetition af eksamensspørgsmålene.</sub> | [LNN trin 1–18](http://lnn.flowclass.dk/) (se [slides](https://joneikholm.dk/ml/habit-arena.html)) · [kør arenaen](https://github.com/joneikholm/habit-arena) og sammenlign modeller |
| 13 | 48 · 24/11 | [Recap + eksamensprojekt](lektioner/13-recap/README.md) | <sub>Repetition af alle emner (ML Opsummering), ML-quiz, gruppedannelse, krav til eksamensprojektet og projektidéer.</sub> | ⭐ [**Obligatorisk 2 = eksamensprojekt**](eksamen/README.md#eksamensprojekt--obligatorisk-2), 18/12 kl. 12:00 · [projektidéer](https://joneikholmkea.github.io/machine-learning/) |
| – | 49–51 · 1/12–15/12 | Projektarbejde | <sub>Arbejde på eksamensprojekt med vejledning (EK/Teams). 15/12: eksamensforberedelse (format, formaliteter).</sub> | |
 
## Kilder
 
- Holdskema: kopi af "Machine Learning valgfag efterår 2026" (Google Docs)
- Kursus-repo: https://github.com/joneikholmkea/machine-learning
- Feedback til underviser: https://forms.gle/UJHJSLxeucujDMwN8
 
> ⚠️ Der kan komme ændringer i planen undervejs. Tjek altid originalskemaet.
 