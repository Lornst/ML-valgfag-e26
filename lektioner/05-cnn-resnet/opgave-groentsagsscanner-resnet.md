# DNN analysis and Vegetable Scanner with ResNet

> Konverteret fra Google Docs. Billeder er ikke med. Se [originalen](https://docs.google.com/document/d/15eqDk3gq2yArOUoPHQ20oB4Ha5pF9lR4zaFY-HKCelU/edit).

## Vegetable scanner for supermarket using the pretrained model ResNet
*(se video først, link i originalen)*

Several supermarkets have self-scan checkouts, which customers are happy with. You take an item, scan the barcode and place the item on the shelf to the right. So far, however, the scanner cannot handle vegetables and fruits. Here, the customer must find the item themselves in a menu on the screen.

## Exercise 1
The folder `dataset_1000_images` (it also contains a reduced folder with 200 images) has 15 different vegetables.

Your task is to create and train a network that can predict which vegetable the customer brings. **An accuracy of min. 51 % is required.**

**You must use a pretrained model.** Use the updated [ResNet model (Colab)](https://colab.research.google.com/drive/1pP_2zL1f0ZLWv7yCoLUy1CODisnnoL1C). For guidance, see the video guide below.

## Exercise 2: camera
We have now come to the hardware part. We need a camera that is ready to film a vegetable and immediately afterwards tell us which vegetable it is.

Colab cannot easily access the camera from Python code. One solution is to install a Python IDE and run the project locally.

1. Install a Python IDE on your PC, e.g. PyCharm, which is free for EK students.
2. Install `cv2` (gets video from the camera).
3. Install `tensorflow`. Mac users can use [this guide](koer-yolo-lokalt.md).
4. Use this Python code to make the camera display video: see [webcam code in the DNN guide](../../guides/dnn-guide.md#hardware).
5. Save the trained model from the exercise above and download the file to your PC.
6. Add code to the `while(True)` loop in the file from step 4 that:
   - imports tensorflow
   - loads the trained model from Exercise 1
   - processes the camera image so it can be used as input to the model (the same way as step 10 in the guide)
   - uses the model to predict which vegetable is in the image
   - prints the answer on the screen

**Tip:** the camera takes 20–50 images per second, so you can take the average of the predictions of e.g. 20 pictures. That makes the text "calmer".

**Tip:** use a more advanced pretrained model, such as ConvNeXt, which uses ideas from transformers. See if you can get a higher accuracy.

## Video guide: how to use ResNet with dog & cat
1. Setup project, imports. Get images from github.com/joneikholmkea/machine-learning
2. Build model. *Correction: at 2:37 it should say `layer.trainable = False`*
3. Create train and test set
4. Train model

*jone@ek.dk 2026*
