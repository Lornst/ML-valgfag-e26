# Lektion 6: YOLO (object detection)

Uge 40 · 29/9 2026

## Pensum-begreber
Object detection vs. klassifikation · bounding boxes · annotering · precision, recall, mAP50 · custom datasæt

## Ressourcer
- Træn YOLOv9-modellen på et custom datasæt (demo i timen)
- [Maskinlæringsquiz](https://mlq.web.app/)
- [Kør YOLO lokalt](../05-cnn-resnet/koer-yolo-lokalt.md)

## Opgaver
- **[Obligatorisk 1: træn YOLOv11 på custom datasæt](../../obligatoriske/obligatorisk-1-yolo.md), frist 13/10**

### Fælles opgave i timen (droppet)
[Original](https://docs.google.com/document/d/1PdrsJ3a5oX9ZwU7HXcm2r7MWt5r4bvMm2zgUnDFogWc/edit). Opgaven blev droppet, men workflowet er godt at kende:
1. Læreren opretter et Roboflow-projekt med klassen **`person`** (præcis den stavemåde) og fordeler 200 billeder, 10 pr. studerende
2. Hver studerende annoterer bounding boxes og eksporterer i YOLOv8-format (zip)
3. En koordinator samler alle zip-filer i ét projekt, tjekker labels og eksporterer fælles
4. Alle importerer, versionerer, træner i Colab og sammenligner mAP50

Pointe: én stavefejl i et label ("Person") giver to klasser og ødelægger nøjagtigheden.
