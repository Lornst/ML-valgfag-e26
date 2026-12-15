# Guide: Sådan samler vi billeder og labels til ét fælles datasæt

> Konverteret fra Google Docs. Se [originalen](https://docs.google.com/document/d/1PdrsJ3a5oX9ZwU7HXcm2r7MWt5r4bvMm2zgUnDFogWc/edit). *Opgaven blev droppet i timen.*

Dokumentet beskriver workflowet for indsamling, annotering og samling af data til vores fælles YOLOv8-model.

## 1. Forberedelse (underviser)
Den her del udføres én gang af underviseren for at sikre fundamentet.

- **Opret projekt:** opret et gratis Roboflow-projekt.
- **Definition af klasse:** vi har besluttet, at klassenavnet skal være `person`. **Vigtigt:** alle skal stave det præcis sådan, med lille "p".
- **Datafordeling:** upload 200 billeder til projektet og fordel dem, så hver studerende ved, hvilke 10 billeder de skal annotere.

## 2. Studerendes opgaver (individuelt)
Hver studerende følger disse trin for sine tildelte billeder.

1. **Konto:** opret en gratis konto på roboflow.com.
2. **Projekt:** opret et nyt projekt i dit workspace.
3. **Upload:** upload dine 10 tildelte billeder.
4. **Annotering:** tegn bounding boxes rundt om hver person på billederne.
5. **Eksport:** eksportér projektet som en zip-fil i formatet YOLOv8.
6. **Aflevering:** send zip-filen til den valgte koordinator.

## 3. Koordinatorens (A) opgaver
Én studerende samler trådene for hele klassen.

1. Alle skriver deres navn/nick i dette dokument.
2. **Samling af data:** importér alle zip-filer fra klassekammeraterne i ét samlet Roboflow-projekt.
3. **Kvalitetssikring:** tjek at alle labels hedder `person`. Ret eventuelle stavefejl eller dubletter (f.eks. hvis nogen har skrevet "Person").
4. **Fælles eksport:** eksportér det samlede projekt som én stor zip-fil i YOLOv8-format.
5. **Deling:** del den endelige zip-fil med hele klassen.

## 4. Træning og evaluering (alle studerende)
Når det fælles datasæt er klar, arbejder alle videre med det.

1. **Import:** importér den store, fælles zip-fil i dit eget Roboflow-projekt.
2. **Versionering:** generér en ny version af datasættet i Roboflow.
3. **Træning:** træn modellen med det udleverede script i Google Colab.
4. **Sammenligning:** sammenlign jeres mAP50-resultater for at se, hvordan modellen performer.

## ⚠️ Vigtigt at huske
- **Præcision med navne:** klassenavnet skal være `person`. Ikke "Person", ikke "menneske", ikke "human".
- **Konsekvens:** én stavefejl betyder, at modellen tror, der er to forskellige klasser, og det ødelægger nøjagtigheden.
