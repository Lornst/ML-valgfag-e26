# Obligatorisk 1: Train YOLOv11 model on custom dataset

> Konverteret fra Google Docs. Se [originalen](https://docs.google.com/document/d/1jfw2QdF73hqPYgy4KclbCjXrxRNYflm6LTP4mfp0rFE/edit). Lektion 6 (uge 40). **Frist: 13/10 2026.**

*(Undertitel i originalen: "Train Yolov26 model on custom dataset")*

## Obligatorisk opgave
Med udgangspunkt i koden, der blev demonstreret i timen, skal du:

- træne YOLOv11-modellen på et datasæt fra Roboflow (link i originalen) eller på det datasæt, vi laver i fællesskab i timen ([guide](../lektioner/06-yolo/opgave-faelles-datasaet.md)).
- Du er velkommen til at bruge Colab eller din egen computer (kræver GPU).

Det afgørende er, at du kan se et tal for disse tre:

| Metrik | Betydning | Krav ("all") |
|---|---|---|
| P | precision | > 0.5 |
| R | recall | > 0.3 |
| mAP50 | average precision ved mindst 50 % overlap | > 0.2 |

Roboflow-key: se linket i originalen.

## Tips
- Det kan tage mange CPU-ressourcer. Det er en fordel, hvis du har adgang til en GPU.
- Du kan bruge Roboflow til at hente datasættet, men det er ikke et krav.
- [Kør YOLO lokalt](../lektioner/05-cnn-resnet/koer-yolo-lokalt.md)

## Aflevering
Send screenshots med annotationer af det mest spændende ved din løsning til ITSLearning.

*jone@ek.dk, sep. 2026*
