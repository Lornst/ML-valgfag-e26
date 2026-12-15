# Keras-model til webserver (Flask): oversigt

Kilde: [Jon's Keras to webserver guide v2](https://docs.google.com/document/d/1-2aMsHWIk9sqI4Z2X3ycqlf67JgkApfOAu6ntW1IXgQ/edit). Bruges i [lektion 3](../lektioner/03-backprop-deploy/README.md). Eksemplet er en OR-gate, men du kan bruge en hvilken som helst model.

## Trin
1. **Ubuntu:** Docker-container lokalt (anbefales) eller en cloud-instans (mindst 2 GB RAM, fordi TensorFlow fylder over 0,5 GB)
2. **Python + venv**
   ```bash
   apt update && apt upgrade
   apt install python3-venv          # use python3.12 if TF doesn't support your version
   mkdir /home/predict && cd /home/predict
   python3 -m venv myVenv && source myVenv/bin/activate
   ```
3. **Flask:** `pip install Flask`, og test en hello-world `app.py` (`app.run(host='0.0.0.0')`)
4. **TensorFlow:** `pip install --upgrade pip && pip install tensorflow`, og verificér med `python3 -c 'import tensorflow as tf; print(tf.__version__)'`
5. **HTML-skabelon:** `templates/index.html` med en form (`in1`, `in2`, method post) og `{{ result }}`
6. **Model:** tilføj `model.save("model.keras")` i Colab efter `fit()` → download → `docker cp ./model.keras myUbuntu:/home/predict`
7. **app.py:** indlæs med `load_model('model.keras')`, lav en route med `methods=['post','get']`, læs `request.form.get(...)`, lav et `np.array([[float(in1), float(in2)]])` → `model.predict` → `render_template('index.html', result=...)`, alt pakket ind i try/except
8. **Test:** `python3 app.py` → åbn http://localhost

**Husk:** har du skaleret dine data under træningen, skal scaleren gemmes med pickle og indlæses i Flask, ellers bliver forudsigelserne forkerte.

## Valgfrit: cloud
AWS/Azure-instans med åben port 80. Login: `ssh -i keyfile.pem ubuntu@<ip>`. `.pem`-filen skal have rettigheder `chmod 400`. På Windows: fjern nedarvede rettigheder i fanen Security, eller brug PuTTY.
