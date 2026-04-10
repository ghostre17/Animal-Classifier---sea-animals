## Image classification Dicoding
Project ini menggunakan Tensorflow dan keras untuk training model

## Dataset
Dataset menggunakan sea animal yang mempunyai 23 class yang berbeda

## Model Architecture
Model menggunakan CNN dengan beberapa Conv2D, Maxpooling, BatchNormalization, dan Dense layer

## Training
Training dilakukan 3 sesi yang dilakukan dengan sesi pertama train sebanyak 23 epochs, kedua sebanyak 20 epochs, ketiga 20 epochs
Training dilakukan menggunakan beberapa callback yaitu Checkpoint untuk save best model dan early stopping jika akurasi dari training stuck

## Hasil Training
Epoch 3/20
94/94 ━━━━━━━━━━━━━━━━━━━━ 202s 2s/step - accuracy: 0.9573 - loss: 0.3992 - val_accuracy: 0.9080 - val_loss: 0.6146 - learning_rate: 1.0000e-04

## Cara Run
streamlit run inference.py

## Hasil Inference

