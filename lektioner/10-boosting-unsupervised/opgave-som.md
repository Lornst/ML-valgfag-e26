# Self organizing map-opgave

> Konverteret fra Google Docs. Se [originalen](https://docs.google.com/document/d/1jyx4DlPkU_1vwQXeZDaUNDf_LJgLXJUyJStV12Ji2p4/edit).

## Opgave 1: indkøbsmønstre
Dataene består af information om indkøb: år, måned, dato, dag i ugen, kundenummer og vare. Hver kunde har købt mellem 2 og 32 varer.

Din opgave er at finde grupperinger i dataene: både dem, der ligger tæt på hinanden (normale), og dem, der ligger langt fra gennemsnittet (sjældenheder). Den viden kan bl.a. hjælpe virksomheder med at lave anbefalinger baseret på tidligere køb.

Brug gerne denne Python-kode som udgangspunkt: [SOM i DNN-guiden](../../guides/dnn-guide.md#self-organizing-map-som-unsupervised-learning).

**Data:**
- https://github.com/joneikholmkea/machine-learning/blob/main/csv/Groceriesdata.csv
- eller alternativt: https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data

**Delopgaver:**
1. Hent data ind fra fil
2. Udvælg relevante kolonner
3. Forbered data
4. Lav modellen (med MiniSom)
5. Træn modellen
6. Tegn et 2D-kort af modellen
7. Vis en optælling af varer for hver "winner". F.eks. på position (2,1):
   - mælk: 11
   - brød: 4
   - vin: 3
   - osv.

## Opgave 2
Vælg selv et datasæt (f.eks. fra kaggle.com), som du arbejder med i stil med opgave 1.

**Tip:** brug gerne ChatGPT som hjælp, både til at forstå og til at få kode.
