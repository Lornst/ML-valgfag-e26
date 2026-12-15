# Obligatorisk 1: Træn YOLOv11 på et custom dataset

Lektion 6 (uge 40). **Frist 13/10 2026.** Original: [opgavedokument](https://docs.google.com/document/d/1jfw2QdF73hqPYgy4KclbCjXrxRNYflm6LTP4mfp0rFE/edit)

## Opgave

Tag udgangspunkt i koden fra timen, og træn YOLOv11 på enten et datasæt fra Roboflow eller det fælles datasæt, klassen bygger i timen. Du kan bruge Colab eller din egen computer (kræver GPU).

## Godkendelseskrav ("all"-rækken)

| Metrik | Krav |
|---|---|
| P (precision) | > 0.5 |
| R (recall) | > 0.3 |
| mAP50 (average precision ved mindst 50 % overlap) | > 0.2 |

## Tips
- Træningen bruger mange ressourcer, så GPU er en fordel.
- Roboflow er valgfrit til at hente datasættet (Roboflow-key fås via linket i opgaven).

## Aflevering
Screenshots med annotationer af det mest spændende i din løsning → ITSLearning.

## Relateret
- [Fælles datasæt i timen](../lektioner/06-yolo/README.md#fælles-opgave-i-timen-droppet): Roboflow-workflow, klassen `person`
- [Kør YOLOv9 lokalt](../lektioner/05-cnn-resnet/koer-yolo-lokalt.md)
