# Lektion 3: DNN med Python-værktøjer, backpropagation og deploy

Uge 37 · 8/9 2026

## Pensum-begreber
Backpropagation · lokal gradient (δ) · learning rate · momentum · afledt sigmoid · ReLU · deploy af model (Flask)

## Ressourcer: neurale netværk genbesøgt
- [Backpropagation med ReLU](backprop-relu.md) ([original](backprop-relu.md)): fuldt regneeksempel
- [XOR step-by-step](http://joneikholm.dk/ml/derivative_or_not.html): backpropagation der viser, hvorfor den afledte sigmoid-funktion er nødvendig
- [Implementér Keras-modellen i en Python-webserver](../../guides/keras-til-webserver.md) ([original](../../guides/keras-til-webserver.md))
- [XGBoost-demo (Colab)](https://colab.research.google.com/drive/1s77DdJXTtB6QYrbtj6F3A0CzOMIuYQCJ)
- Gennemgang af sidste uges øvelse

## Øvelse: deploy en ML-model til en Python-webserver
[Opgavetekst](opgave-deploy-webserver.md)

1. Sæt en Flask-webserver op i Ubuntu med [guiden](../../guides/keras-til-webserver.md)
2. Vælg én model og deploy den:
   - AND-gate-øvelsen
   - James-øvelsen
   - "Kunde bliver eller ej" fra sidste uge
   - En model på WinePredict-datasættet
   - En model på et Kaggle-datasæt efter eget valg
3. **Aflevér** screenshots af relevant kode og websiden i browseren → ITSLearning (linket er i opgaven)
