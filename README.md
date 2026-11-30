# Keras with TensorFlow – Deep Learning Course

IPYNB notebook where I worked through the
[TensorFlow - Python Deep Learning Neural Network API](https://www.youtube.com/playlist?list=PLZbbT5o_s2xrwRnXk_yCPtnqqo4_u2YGL)
video course by **deeplizard** (21 videos). The code follows the lessons step by step.
Section headings and code comments in the notebook are in Polish.

## What's inside

**1. Simple neural network (videos 3–9)**
- Generating a synthetic dataset: patient age → whether they had side effects from a drug
- Scaling the data with `MinMaxScaler`
- Building a `Sequential` model with `Dense` layers, training it and using a validation set
- Making predictions and plotting a confusion matrix
- Saving and loading a model (`model.save()`, `to_json()`, `save_weights()`)

**2. Convolutional neural network – Cats vs Dogs (videos 10–14)**
- Splitting images into train / valid / test folders
- Loading images with `ImageDataGenerator`
- Building and training a simple CNN (`Conv2D`, `MaxPool2D`)
- Predictions and a confusion matrix on the test set
- Data augmentation (rotation, shift, zoom, flip)

**3. Fine-tuning VGG16 (videos 15–17)**
- Loading the pre-trained VGG16 model
- Replacing the last layer with a 2-class output (cat / dog) and freezing the other layers
- Training and evaluating the fine-tuned model

**4. MobileNet (videos 18–20)**
- Classifying your own images with the pre-trained MobileNet
- Fine-tuning MobileNet on the Sign Language Digits dataset (hand signs for digits 0–9)

## Datasets

- **Cats vs Dogs** – the same photos as in the Kaggle "Dogs vs. Cats" competition, downloaded from Microsoft's public archive
- **Sign Language Digits** – [ardamavi/Sign-Language-Digits-Dataset](https://github.com/ardamavi/Sign-Language-Digits-Dataset)

Both datasets are downloaded automatically by the notebook.

## How to run

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. Turn on the GPU: *Runtime → Change runtime type → T4 GPU*.
3. For the MobileNet section, upload three images to `data/MobileNet-samples`: `1.PNG` (lizard), `2.PNG` (espresso), `3.PNG` (strawberry).
4. *Runtime → Run all*.

## Tech

Python, TensorFlow / Keras, scikit-learn, NumPy, Matplotlib

## Credits

All lessons and the original code: [deeplizard](https://deeplizard.com).
