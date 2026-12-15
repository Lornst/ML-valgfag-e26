# Kør YOLOv9 lokalt

Kilde: [Kør Yolov9 på lokal maskine](https://docs.google.com/document/d/1ATPvCGzCc8M_wt5JM7JJ-lRuciVQPJgoTxgrwT9kTL4/edit)

## macOS (conda)
```bash
brew install miniforge
conda create -n con-env
conda init            # then restart the terminal
conda activate con-env
conda install pytorch torchvision torchaudio -c pytorch
pip install opencv-python pandas ipython psutil tqdm matplotlib seaborn

# GPU on Apple Silicon
conda install -c apple tensorflow-deps
python -m pip install tensorflow-macos tensorflow-metal
```

## Windows (pip, uden conda)
```powershell
python -m venv con-env          # optional
.\con-env\Scripts\activate      # optional
pip install torch torchvision torchaudio
pip install opencv-python pandas requests ipython psutil PyYAML tqdm setuptools matplotlib seaborn
```

## Kør
```bash
git clone https://github.com/WongKinYiu/yolov9.git
cd yolov9
# weights: https://github.com/WongKinYiu/yolov9/releases/download/v0.1/gelan-c.pt

python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device cpu   # CPU
python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device 0     # GPU, Windows
python detect.py --weights gelan-c.pt --conf 0.5 --source 0 --device mps   # GPU, macOS
```
`--source 0` er webcam.
