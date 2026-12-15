# Lektion 2: DNN i Python

Uge 36 · 1/9 2026

## Pensum-begreber
Hele ML-pipelinen: hent data → ryd op → X/y → one-hot → skalering → train/test-split → model → træn → evaluér → forudsig → gem

## Ressourcer
- [DNN Simulator Basic (7 min)](https://screenpal.com/watch/cZnhlxVdII5)
- [Jons video: Simulator → Python med NAND-gate (13 min)](https://www.youtube.com/watch?v=vg9j6pGJs3I)
- [Jons guide til dybe neurale netværk](../../guides/dnn-guide.md) ([original](https://docs.google.com/document/d/1FNqbPIte9t2wwo3CRLtQHv8Gx9ihQNZ3VEHbY7YBWWs/edit))
- Data: [csv-filer](https://github.com/joneikholmkea/machine-learning/tree/main/spring26/lektion2)

## Øvelse: DNN med data fra fil
[Original](https://docs.google.com/document/d/1WprDzr0s8U5zhPn0LcIx8eGCoyIArnY5bZyp6EMUTZQ/edit)

Formål: praktisk erfaring med at forbehandle rigtige data og bygge og tune et netværk i Keras, dvs. hele pipelinen fra start til slut.

### Videoer (Jon), ét trin pr. video
1. [Clone repo, load file](https://screenpal.com/watch/c0QjjZVCXSc)
2. [Remove rows with missing data](https://screenpal.com/watch/c0QjQYVCl12)
3. [Extract X and y](https://screenpal.com/watch/c0QjQMVClXT)
4. [get_dummies](https://screenpal.com/watch/c0Q2XrVCvbR)
5. [Column names, NumPy array](https://screenpal.com/watch/c0Q2FvVCwG9)
6. [StandardScaler](https://screenpal.com/watch/c0Q2qZVCw8c)
7. [Split data](https://somup.com/c0Q2q9AN3C)
8. [Create and train model](https://screenpal.com/watch/c0Qrj7VC73g)
9. [Evaluate model](https://screenpal.com/watch/c0QrQFVC7td)
10. [Predict new customer and save model](https://screenpal.com/watch/c0QrQvVC7vV)

### Opgave: bliver kunden eller ej?
Følg trin-guiden og træn en model på kundedata. Svar på:
- Hvad er den bedste accuracy, du kan få?
- Forlader denne nye kunde firmaet?
  Frankrig · credit score 600 · mand · 40 år · tenure 3 år · balance $60.000 · 2 produkter · har kreditkort: ja · aktivt medlem: ja · estimeret løn $50.000
- *Korrekt svar: kunden forlader IKKE firmaet.*

**Aflevér** screenshot fra Colab med kode, dataforberedelse, træning og forudsigelse → ITSLearning. Tag ekstraopgaverne med, hvis du har lavet dem.

### Ekstra 1: forudsig karakterer
Kaggle-datasæt med studerendes karakterer: find bedste accuracy, ret kategoriproblemet (tal → tekst), indtast data om dig selv og se hvilke inputs der påvirker karakteren.

### Ekstra 2: freestyle
Find selv et datasæt (Kaggle har 3000+ klassifikations- og 500+ regressionsdatasæt), træn og se hvilken accuracy du kan nå.
