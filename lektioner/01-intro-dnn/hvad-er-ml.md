# What is Machine Learning: noter

Opsummering af [introduktionsdokumentet](https://docs.google.com/document/d/1ZrUyT91eeE6BfRWA7p5D_aUKLL0mjoapPyEtk4uMgcY/edit) (Jákup Wenningstedt Hansen). De vigtige afsnit er markeret med rødt i originalen.

## Spørgsmål du skal kunne svare på
1. Hvad kan være AI, men ikke ML?
2. Er deep learning også ML?
3. Hvad er regression?
4. Hvad er klassifikation?
5. Hvad er supervised learning?
6. Hvordan ved man, om et system er trænet korrekt?

## Kernepunkter
- **AI:** kode, teknik eller algoritme, der lader en maskine efterligne menneskelig kognition. AI er blevet populært pga. meget mere data, bedre algoritmer og mere regnekraft.
- **ML:** en delmængde af AI. Statistiske metoder lader maskinen forbedre sig med erfaring i stedet for at blive programmeret eksplicit.
- **Deep learning:** en delmængde af ML (neurale netværk med mange lag).
- **Supervised learning:** trænes på kendt input og kendt output og forudsiger output for nye data.
  - **Klassifikation:** forudsiger en *label/kategori* (spam/ikke spam)
  - **Regression:** forudsiger en *mængde* (temperatur, strømforbrug)
- **Unsupervised learning:** finder skjulte mønstre i data uden labels. Den mest almindelige teknik er **clustering**.
- **Valg af algoritme:** der findes ingen bedste metode, så det er trial and error. Fleksible modeller kan overfitte (de modellerer støj), mens simple modeller er lettere at fortolke, men mindre præcise.
- Klassifikation, regression og clustering kan alle løses med neurale netværk.
