# Jon's Keras to webserver guide v2

> Konverteret fra Google Docs. Skærmbilleder er ikke med. Original: [Google Docs](https://docs.google.com/document/d/1-2aMsHWIk9sqI4Z2X3ycqlf67JgkApfOAu6ntW1IXgQ/edit)

This guide shows how to deploy a Keras model to Flask (Python webserver). The user can enter new values and receive a prediction from the model.

It uses a simple OR-gate predictor, but you are welcome to use any model you like.

## Guide to run a Keras model in a webserver

### 1. Get Ubuntu, using either a. or b.
- a. Install Ubuntu via Docker on your local Windows/macOS computer and start it (**recommended**)
- b. Create an Ubuntu instance in the cloud (Azure, AWS etc.) and connect to it ([see below](#optional-guide-to-get-a-cloud-instance-of-ubuntu))

The steps below require that you have opened a bash session inside Ubuntu as described in step 1. The command `sudo` may not be needed. Docker start/stop container: see the guide linked in the original.

### 2. Install Python
```bash
apt update                 # get the latest package information
apt upgrade                # install the latest packages
apt install python3-venv   # adds support for virtual environments (best practice to avoid version conflicts)
```
If your Python is too new for TensorFlow, install Python 3.12 instead:
```bash
apt install python3.12 python3.12-venv
python3.12 -m venv .venv
source .venv/bin/activate
```
You may have to use `sudo` in front of the commands.

### 3. Activate a new virtual environment in a new folder: `~/predict`
```bash
cd /home
mkdir predict              # create new folder; you may change the name
cd predict
python3 -m venv myVenv     # create the virtual environment called myVenv
source myVenv/bin/activate # activate it
python3                    # should launch the Python console. Exit with CTRL-D
```

### 4. Install Flask (Python webserver)
```bash
pip install Flask
```

### 5. Create a Python webserver script
Make sure the text editor nano is installed first. If not: `apt install nano`
```bash
nano app.py   # create a new Python file using nano
```
Add this content to `app.py` (shows "Hello World! …" in the browser):
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello World! Prediction is coming…'

if __name__ == '__main__':
    app.run(host='0.0.0.0')
```
Verify that the script is correct: `python3 app.py`. It should say "Running on …".

Check in your browser with IP 127.0.0.1 or localhost. If it shows a webpage, you are doing great. Stop the script with CTRL+C.

### 6. Install TensorFlow
```bash
pip install --upgrade pip
pip install tensorflow   # download is > 0.5 GB
```
*No longer recommended:* if it complains about missing h5py, try:
```bash
pip install --upgrade pip setuptools wheel
apt-get update && apt-get install -y \
    python3-dev libhdf5-dev libhdf5-serial-dev build-essential \
    libblas-dev liblapack-dev gfortran pkg-config
pip install --upgrade tensorflow
```
Verify that TensorFlow is installed (there might be a 'dlerror'):
```bash
python3 -c 'import tensorflow as tf; print(tf.__version__)'
```

### 7. Prepare an HTML template file (`index.html`)
```bash
cd /home/predict
mkdir templates
cd templates
nano index.html   # create a new empty .html file
```
Add these 11 lines:
```html
<html>
<body>
<h2>OR gate predictor, made with Keras, Tensorflow</h2>
<form method='post'>
Input A: <input type='text' name='in1' placeholder='1 or 0' /></br>
Input B: <input type='text' name='in2' placeholder='1 or 0' /></br>
<input type='submit'/>
</form>
<h3>The result is {{ result }}</h3>
</body>
</html>
```
This is standard HTML with one difference: the 3rd line from the bottom. The double curly braces around `result` refer to a Python variable called `result`. The Python script calculates the result and returns a webpage with the value inserted.

### 8. Get the Keras model
1. In Google Colab, open your own project (alternative: use the OR-gate project; make sure you have all the necessary imports).
2. Make sure you have this line after `model.fit(...)`:
   ```python
   model.save("model.keras")
   ```
3. Run the entire project.
4. In Colab, click the folder icon in the left panel. You should see the `.keras` file. (Any name ending in `.keras` works.)
5. Download it to your PC.

Now copy the `.keras` file from the host into Ubuntu. Open a new PowerShell/Terminal on the host and run:
```bash
docker cp ./myfile myUbuntu:/path/to/folder
```
- `docker cp`: copies file(s)
- `./myfile`: the source file in the current directory on the host
- `myUbuntu:/path/to/folder`: the container name + destination path in the container's file system

Back in the Ubuntu terminal:
```bash
cd /home/predict
ls
```
You should see `app.py  model.keras  templates  venv`. If you see this, including the `.keras` file, you are ready to proceed.

### 9. Complete the script `app.py`
```bash
cd /home/predict
```
Replace the content of `app.py` with the following (updated 20/3/23 with a try-except block):
```python
from flask import Flask, render_template, request
from tensorflow.keras.models import load_model
import numpy as np

app = Flask(__name__)
model = load_model('model.keras')  # created in Colab, downloaded and copied into the container

@app.route('/', methods=['post', 'get'])  # GET for the first page load, POST for the form submit
def predict():  # this function can have any name
    try:
        in1 = request.form.get('in1')  # get the two numbers from the request object
        in2 = request.form.get('in2')
        if in1 == None or in2 == None:  # check if any number is missing
            return render_template('index.html', result='No input(s)')
            # render_template injects the variable 'result' and sends index.html to the browser
        else:
            arr = np.array([[float(in1), float(in2)]])  # cast strings to floats and make a 2D numpy array
            predictions = model.predict(arr)            # make a new prediction
            return render_template('index.html', result=str(predictions[0][0]))
            # the result is row 0, column 0, cast to string
    except Exception as e:
        return render_template('index.html', result='error ' + str(e))

if __name__ == '__main__':
    app.run(host='0.0.0.0')
```

### 10. Test
This loads the new version of `app.py`:
```bash
python3 app.py
```
Open 127.0.0.1 or localhost in the browser. If you made it this far, congratulations!

> **Scaled data?** Use pickle to save the scaler object from training to a file. Upload the file to the Flask folder and load it with pickle.

---

## OPTIONAL: guide to get a cloud instance of Ubuntu

1. Create an Ubuntu instance on Amazon AWS, Azure or similar.
   - Pick an instance with at least 2 GB RAM, because TensorFlow is rather large (> 0.5 GB).
   - During creation you are asked to create a `.pem` file for access. Keep the filename short and simple (max 8 characters, no special characters). Save it in a safe folder; you will need it later.
2. Open port 80 on the cloud instance (look up how on Google/ChatGPT).
3. **Connect using the terminal.** You need a Linux/Mac terminal or Windows Git Bash (or PowerShell).

   Navigate to the folder where your `.pem` file is located with `cd` and `ls` (`%` marks a terminal command and `//` a comment; don't type them):
   ```
   % ls           // list all folders and files
   % cd myFolder  // navigate into myFolder
   % cd ..        // navigate out of the current folder
   % cd           // navigate back to the home folder
   ```
   The `.pem` file should have the permissions `-r--------`. See permissions with `ls -l`. If they differ, fix them:
   ```bash
   chmod 400 keyfile.pem   # sets permissions to -r--------
   ```
   If the file is too open, ssh will refuse it. In Windows Git Bash it looks like `-r--r--r--` after `chmod 400`, which should be okay.

   Then connect:
   ```bash
   sudo ssh -i keyfile.pem ubuntu@1.2.3.4   # replace with your instance's IP. "sudo" may not be needed in PowerShell
   ```
4. **Windows PowerShell complains ".pem file is too open"** (thanks to Thomas Simonsen for this tip):
   1. Locate the `.pem` file in Windows File Explorer and right-click it
   2. Properties → Security → Advanced
   3. Click "Disable inheritance"
   4. Click "Convert all permissions…" (the upper button)
   5. Remove all permission entries except your own Windows user
   6. Click OK, and try ssh in PowerShell again
   7. If it still doesn't work, use PuTTY instead (tutorial linked in the original).

---
*Jon Eikholm, KEA 2026 · jone@ek.dk · Comments are welcome.*
