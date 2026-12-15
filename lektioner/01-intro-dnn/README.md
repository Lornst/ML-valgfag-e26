# Lektion 1: Klassifikation, intro til Deep Neural Networks

Uge 35 · 25/8 2026

## Pensum-begreber
AI vs. ML vs. deep learning · supervised/unsupervised · klassifikation vs. regression · neuron, vægt, bias, lag · forward propagation · logiske gates (AND, OR, XOR)

## Ressourcer
- [Hvad er maskinlæring (introduktion)](https://docs.google.com/document/d/1ZrUyT91eeE6BfRWA7p5D_aUKLL0mjoapPyEtk4uMgcY/edit), opsummeret i [hvad-er-ml.md](hvad-er-ml.md)
- [Oversigt over ML-teknologier (billede)](https://www.dropbox.com/s/p6acwsbwjn1lj3k/ML%20overview%20image.png)
- [3 min. video om logiske gates (AND, OR)](https://youtu.be/WII9HWnf3V4)
- [Maskinlæringsstak (billede)](https://drive.google.com/file/d/1Po0UP72VLIVJ8Ic_tbv7XFuq8Orc65aw/view)
- [DNN-simuleringsværktøj](https://dnn.jakup.dk/)
- Live-opgaver i timen: [lnn.flowclass.dk](http://lnn.flowclass.dk/) ("Oversigt", "Forstå Deep Neural Network")

## Opgaver

### 1. DNN-simulatorøvelse (AND, OR, XOR)
[Original](https://docs.google.com/document/d/1OHC7-XYqs3yjxj9DnBKqBofyBB_rS0QceL-lBRAbUo0/edit)
- I setup: vælg Ex.2 (XOR), men lav den om til **AND** og træn
- Derefter **OR**
- Til sidst **XOR**. Den virker ikke med standardopsætningen (samme grund som Google Sheet-XOR-eksemplet). Kan du alligevel få den til at virke?
- Ekstra: video om simulatoren med NAND-gate (12 min) og en video om backpropagations historie

### 2. DNN-simulatorøvelse (James McCaffrey)
[Original](https://docs.google.com/document/d/11tZXr-dXhXkSlXiX2LfWWFIvqmBsH2uFhkaZIOCXYOQ/edit)
- Se de første 35 min af McCaffrey-videoen for at forstå problemet
- **Data:** træn på de første 5 rækker, test på den sidste
- **Dataforberedelse:** alt skal skaleres til −1.0…1.0. Køn: −1.0/1.0 (M/F). Religion splittes i 3 kategorier (one-hot)
- Øvelse 1: indsæt træningsdata og en net-opsætning der passer
- Øvelse 2: klik på hver input-neuron (ikke bias), indsæt testdata, tryk "Forward Propagation". Spørgsmål: giver din løsning også "Dem"?

### 3. Python-øvelse (AND, OR, XOR) med Keras
[Original](https://docs.google.com/document/d/1XitRJ-wDaC5sI0gtZExHJkipJ4LaiAyDkrXMR-poHvM/edit)
- Videoer: [Colab + model](https://screenpal.com/watch/c0QiI5VCQFO) · [AND gate](https://screenpal.com/watch/c0Qi21VCQ0s) · valgfri: "Fra DNN-simulator til Keras" (11 min)
- Lav en klassifikationsløsning i Python/Keras: AND → OR → XOR

### 4. Python-øvelse (James McCaffrey) med Keras
[Original](https://docs.google.com/document/d/1slBsqh6FAm2qxcQ-dB3sWr6ovz0Q1AjkumJyNrxN-8w/edit)
- Samme data som simulatorøvelsen (5 rækker træning, sidste række test)
- Øvelse 1: forbered data (−1…1, one-hot) og gem i et NumPy-array
- Øvelse 2: byg en Keras-model, træn, og forudsig "Democrats"
- **Aflevér** screenshot fra Colab med kode, dataforberedelse, træning og forudsigelse

## Andet
- [Feedback til underviser](https://forms.gle/UJHJSLxeucujDMwN8)
