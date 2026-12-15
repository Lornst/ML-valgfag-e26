# Lektion 10: Boosting trees og unsupervised learning

Uge 45 · 3/11 2026

## Pensum-begreber
Boosting (mange svage træer der retter hinandens fejl) · XGBoost · self-organizing map (SOM): grid, winner node, distance map · k-means clustering · reinforcement learning (valgfrit)

## Ressourcer

**Boosting**
- [Én slide til at forstå tree boosting](http://lnn.flowclass.dk/slides/boosting-training.html)
- [XGBoost-kode (Colab)](https://colab.research.google.com/drive/1s77DdJXTtB6QYrbtj6F3A0CzOMIuYQCJ): træn og forudsig på et nyt datasæt
- "Python-kode med decision tree & XGBoost" (Colab, linket fra originalskemaet)

**Self-organizing maps**
- [Tegning af SOM fra timen](https://drive.google.com/file/d/10a58DpQg5U22baJVLsQ_np4WOEyx0DHa/view)
- [Simpel tegning af SOM (Wikipedia)](https://en.wikipedia.org/wiki/Self-organizing_map)
- [AS-artikel 2: SOM (algobeans)](https://algobeans.com/2017/11/02/self-organizing-map/)
- [Test denne kode: samarbejd om farver (Colab)](https://colab.research.google.com/drive/19Uc8syyp2HIBhWYht0Wyi3rusUnKyubj)
- [Kreditkortansøgninger.csv](https://drive.google.com/file/d/1m-kUyibqkh2dtF-8wV05GPEFzO1hTcjH/view), bruges i SOM-afsnittet af [DNN-guiden](../../guides/dnn-guide.md#som) til at finde svindel

**K-means**
- Demo: k-means-clustering
- Datasæt: [Ultimate Spotify Tracks DB](https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db) (brug dette i dag) · [Spotify dataset 2](https://www.kaggle.com/datasets/vatsalmavani/spotify-dataset)
- [Codeshare fra timen](https://codeshare.io/adbjmZ)

**Robotik (valgfrit)**
- [Intro til cart-pole-problemet](https://www.youtube.com/watch?v=2sp_eucoX2I)
- [Fysisk inverteret pendul med reinforcement learning](https://www.youtube.com/watch?v=B4E9tGmONn0)
- [Dobbelt inverteret pendul](https://www.youtube.com/watch?v=Xukqv6zPYP8)

## Opgaver

### SOM-opgave
[Original](https://docs.google.com/document/d/1jyx4DlPkU_1vwQXeZDaUNDf_LJgLXJUyJStV12Ji2p4/edit)

**Opgave 1: indkøbsmønstre.** Data: år, måned, dato, ugedag, kundenummer, vare (2–32 varer pr. kunde). Find grupperinger, både de normale og sjældenhederne. Det kan bruges til anbefalinger.
- Data: [Groceriesdata.csv](https://github.com/joneikholmkea/machine-learning/blob/main/csv/Groceriesdata.csv) eller [Kaggle country data](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data)
- Trin: hent data → vælg kolonner → forbered → lav model (MiniSom) → træn → tegn 2D-kort → tæl varer pr. winner, f.eks. position (2,1): mælk 11, brød 4, vin 3

**Opgave 2:** vælg selv et datasæt (f.eks. fra Kaggle) og lav det samme. ChatGPT må gerne bruges som hjælp.

### Spotify-øvelse
Hent dine egne playlister fra Spotify og lav forudsigelser med din k-means-model.
