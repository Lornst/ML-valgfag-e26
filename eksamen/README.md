# Eksamen

## Format

- **Mundtlig eksamen:** 5.–8. januar 2027, intern censor
- **30 min i alt pr. studerende:**
  - 10 min præsentation (uden afbrydelser)
  - ca. 12–15 min samtale om projektet og pensum generelt. **DNN-modellen skal kunne forklares.**
  - 5 min votering
  - 3 min til at komme ind og ud
- Evt. løse en LNN-opgave (valgfrit)
- Du må medbringe bøger, PowerPoint, PDF'er osv. og gerne en ven.
- **Du skal kunne forklare hver linje i din egen kode.**
- Krav: du skal kunne svare på minimumsspørgsmålene → [pensum.md](../pensum.md)

## Eksamensprojekt (= obligatorisk 2)

Byg en ML-løsning, der viser din viden inden for pensum. Ingen skriftlig rapport. Gruppearbejde er tilladt.

**Krav:**
1. Beskriv kort det problem, du vil løse
2. Find et datasæt (f.eks. kaggle.com)
3. Forbered dataene
4. Træn en model
5. Evaluer modellens kvalitet

**Valgfrit:** udgiv modellen på en webserver. Det er også fint at demonstrere i Colab eller en anden Python-editor.

**Mulige metoder:**
- Supervised: DNN (f.eks. bankkunde bliver/forlader), CNN (f.eks. håndskrevne cifre), GPT-finetuning og inferens
- Unsupervised learning
- Andre metoder: få dem godkendt hos jone@ek.dk

**Aflevering:** GitHub-link + skærmbilleder med tekst og pile af de mest interessante dele (ligesom obligatorisk 1). **Wiseflow, deadline 18/12 2026 kl. 12:00.**

Vejledning på EK og over Teams (book møde via jone@ek.dk). Er læreren ikke i klassen, så bank på døren til lærerkontoret.

## Eksamensvejledning (Exam guide)

Forbered en PowerPoint med:
- Disposition
- Nøglepunkter, kun som overskrifter, uden brødtekst (du skal ikke læse op fra slides)
- Screenshots af udvalgte dele af koden
- Screenshots af applikationen/forudsigelser
- Grafik der hjælper lærer og censor med at forstå projektet

Hold præsentationen på max 10 min. Censor kan stille et par spørgsmål undervejs.

**Jon synes:** kommentarer i koden er ikke godt, og slides skal have meget lidt tekst (gerne overskrifter).

Kilde: [Exam guide](https://docs.google.com/document/d/1BZ-Z8JVhdNRf-54_v4UCw7e941kGtS4w1dqCYiTmyG4/edit) · Video: [Guide til at lave god aflevering](https://screenpal.com/watch/cZnq2JVdPr6)

## Projektidéer (fra lærerens side)

https://joneikholmkea.github.io/machine-learning/ har teknikker og datasæt til hver idé:

1. Find anomalier i IoT- eller netværkstrafik (Isolation Forest, DBSCAN, autoencoders; NASA CMAPSS turbofan, network anomaly dataset)
2. Klassificér domænespecifikke billeder
3. Forudsig maskinfejl
4. Dynamisk prismodel
5. Forudsig kundefrafald (churn)
6. Musikanbefalingssystem

## Forberedelse

- [ML-spørgsmål / quiz](https://mlq.web.app/)
- [ML Opsummering](https://docs.google.com/document/d/1tCARRviqxV-EUrgJ1POgoat2RExmQldD5MhBeGJ4P8E/edit): emneliste, se [pensum.md](../pensum.md)
