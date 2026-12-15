# Lektion 12: "Personlig helper"-model (Habit Arena)

Uge 47 · 17/11 2026 · [Slides](https://joneikholm.dk/ml/habit-arena.html) · [GitHub: habit-arena](https://github.com/joneikholm/habit-arena)

Du logger dine vaner hver dag (søvn, kaffe, motion) og dit humør om aftenen (1–10). Modellerne bruger gårsdagens vaner til at forudsige dagens humør. Du skriver selv modellernes kode i LNN og ser, hvilken model der vinder.

## Pensum-begreber
Baseline · afvigelse · kovarians · varians og standardafvigelse · Pearsons r · lineær forudsigelse · min-max-skalering · én neuron (vægtet sum + bias) · error · vægtopdatering · epoch · momentum

> Det her er en god repetition af eksamensspørgsmålene om vægte, bias, error, learning rate og momentum.

## Trin (LNN-emnet "Habit Arena")

**Model 1: middelværdi (baseline)**
1. `mean`: gæt på gennemsnittet. Alle andre modeller skal slå den.

**Model 2: Pearson (den vane med stærkest sammenhæng)**

2. `deviations`: værdi minus middelværdi (summer altid til 0)
3. `covariance`: middelværdien af produkterne af afvigelser. Positiv betyder, at listerne bevæger sig sammen.
4. `std`: varians = kovarians med sig selv, std = kvadratroden af variansen
5. `pearson` (boss): `r = cov / (std_x · std_y)`, altid mellem −1 og 1
6. `strength`: `abs(r)`, fordi en stærk negativ sammenhæng forudsiger lige så godt
7. `safe_strength`: en konstant kolonne har std 0 og får −1
8. `best_column`: vælg kolonnen med størst styrke
9. `slope`: `r · std_y / std_x`
10. `line_predict` (boss): `mean_y + slope · (x − mean_x)`

*Korrelation er ikke kausalitet.*

**Model 3: én neuron (alle vaner på én gang)**

11. `scale`: min-max til 0..1
12. `output`: Σ input·vægt + bias (bias er et input der altid er 1). Ingen sigmoid, fordi humør er et tal.
13. `error`: target − output (negativ betyder, at gættet var for højt)
14. `update`: `w = w + lr · error · input`
15. `epoch` (boss): opdatér for hver dag efter tur
16. `train`: mange epochs, startende fra vægte = 0
17. `velocity`: momentum beholder en del af sidste skridt
18. `train_momentum` (boss)

## Arenaen
```bash
git clone https://github.com/joneikholm/habit-arena.git
cd habit-arena
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload    # http://localhost:8000
```
Indsæt din LNN-kode i `models/mean_baseline.py` (trin 1), `models/pearson.py` (trin 10) og `models/neuron.py` (trin 18), og genstart. Under Backtest → Synthetic er der 60 opdigtede dage, og "The hidden rule" viser, hvad dataene er lavet ud fra. Live: log dine egne dage.
