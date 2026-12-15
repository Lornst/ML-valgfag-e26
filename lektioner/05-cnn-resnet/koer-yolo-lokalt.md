# Kør Yolov9 på lokal maskine

> Konverteret fra Google Docs. Se [originalen](https://docs.google.com/document/d/1ATPvCGzCc8M_wt5JM7JJ-lRuciVQPJgoTxgrwT9kTL4/edit).

For at køre YOLOv9 på din egen maskine:

## macOS
Installér:

1. brew (guide i originalen)
2. miniforge, conda:
   ```bash
   brew install miniforge
   conda create -n con-env
   conda init
   # restart terminal
   conda activate con-env
   ```
3. pytorch: `conda install pytorch torchvision torchaudio -c pytorch`
4. cv2: `pip install opencv-python`
5. pandas: `pip install pandas`
6. iPython: `pip install ipython`
7. psutil: `pip install psutil`
8. tqdm: `pip install tqdm`
9. matplotlib: `pip install matplotlib`
10. seaborn: `pip install seaborn`

For at kunne bruge GPU'en på Apple M1-chips:
```bash
conda install -c apple tensorflow-deps
python -m pip install tensorflow-macos
python -m pip install tensorflow-metal
```

## Windows med pip (uden conda)
1. Installér Python
2. Gå til VS Code
3. Klon git-projektet
4. Åbn en terminal. Sørg for at `cd` til det aktuelle projekt.
5. *(5 og 6 er ikke nødvendige)* Lav en venv: `python -m venv con-env`
6. Aktivér venv: `.\con-env\Scripts\activate`
7. Installér pytorch: `pip install torch torchvision torchaudio`
8. Resten:
   ```powershell
   pip install opencv-python
   pip install pandas
   pip install requests
   pip install Ipython
   pip install psutil
   pip install PyYAML
   pip install tqdm
   pip install setuptools
   pip install matplotlib
   pip install seaborn
   ```

## Klon repo og hent weights
- Klon git-repo: https://github.com/WongKinYiu/yolov9.git
- Download weights: https://github.com/WongKinYiu/yolov9/releases/download/v0.1/gelan-c.pt

## Kør scriptet
Uden GPU:
```bash
python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device cpu
```
Med GPU (Windows):
```bash
python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device 0
```
Med GPU (macOS):
```bash
python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device mps
```
