# Lektion 5: CNN med prætrænede modeller (ResNet)

Uge 39 · 22/9 2026

## Pensum-begreber
Transfer learning · prætrænet model (ResNet, ConvNeXt) · frys lag (`layer.trainable = False`) · inference fra webcam (OpenCV)

## Ressourcer
- Forbedret conv-model
- [ResNet (Colab)](https://colab.research.google.com/drive/1pP_2zL1f0ZLWv7yCoLUy1CODisnnoL1C)
- Øvelser på [lnn.flowclass.dk](http://lnn.flowclass.dk/)
- [Kør Python lokalt](koer-yolo-lokalt.md) ([original](https://docs.google.com/document/d/1ATPvCGzCc8M_wt5JM7JJ-lRuciVQPJgoTxgrwT9kTL4/edit))

## Øvelse: grøntsagsscanner med ResNet
[Original](https://docs.google.com/document/d/15eqDk3gq2yArOUoPHQ20oB4Ha5pF9lR4zaFY-HKCelU/edit)

Case: selvbetjeningskasser kan ikke scanne frugt og grønt, så kunden skal selv finde varen i en menu.

**Opgave 1:** `dataset_1000_images` (der er også en version med 200 billeder) har 15 slags grøntsager. Træn et netværk, der forudsiger grøntsagen. **Mindst 51 % accuracy, og du skal bruge en prætrænet model** (den opdaterede ResNet).

**Opgave 2: kamera**
1. Installér en Python-IDE lokalt (PyCharm er gratis for EK-studerende)
2. Installér `cv2` og `tensorflow`
3. Få kameraet til at vise video (se webcam-koden i [DNN-guiden](../../guides/dnn-guide.md#hardware))
4. Gem den trænede model og hent den ned
5. I `while(True)`-løkken: indlæs modellen → forbered billedet (som trin 10 i CNN-guiden) → forudsig → skriv svaret på skærmen

Tips: tag gennemsnittet af ca. 20 forudsigelser, så teksten bliver roligere. Prøv også ConvNeXt (bygger på idéer fra transformers) for højere accuracy.

**Videoguide (ResNet med kat og hund):** setup og imports (billeder fra kursus-repoet) → byg model (rettelse ved 2:37: `layer.trainable = False`) → train/test-sæt → træn.
